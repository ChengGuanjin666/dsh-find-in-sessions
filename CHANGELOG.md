# Changelog

## 0.3.1 — 2026-12-15

### 修复

- **全局检索没有按工作区合并**：同一工作区下的多个会话各占一行，且行标题都是工作区目录名（`cwd` 尾段），出现多个无法区分的 `daylife` 行。现在全局结果改为三级结构：**工作区 → 会话 → 命中**。
  - 第一级按会话 header 的 `cwd` 合并同一工作区的会话，计数为工作区内命中总和、时间为最新命中时间；没有 `cwd` 的会话归入「未知工作区」。
  - 第二级为会话，标题优先取日志里 `session/title` 事件的标题（索引 `sessions` 表新增 `title` 列，`INDEX_VERSION` 升到 2，旧索引自动重建一次）；没有标题时退回「工作区名 · 短 id」，保证同一工作区下多个会话仍可区分。
  - ↑↓ / F3 自动展开时同时展开工作区与会话两层；会话的「显示全部 N 条」入口保留在第二级行。

## 0.3.0 — 2026-12-15

### 适配 DSH 0.3.0

- `/session-search` 路由改为在 `webServer.register()` 声明 `auth: 'required'`，由宿主的 `webserver/authorize` 统一做 Host/Origin 信任检查和会话凭据鉴权；删除对 `connection.requestRejection()` 的手动调用（DSH 0.3.0 已移除该 API）。
- `engines.dsh` 调整为 `>=0.3.0-rc.2 <0.4.0-0`，`engines.node` 与 DSH 0.3.0 对齐为 `^24.22.3 || >=26.13.1`。0.2.x 宿主不再在兼容范围内。
- 核对 0.3.0 合约：`sessionPersistence` 的 `list / stat / open`、`session/event` / `session/created` / `session/disposed`、`ctx.sessions.binding`、`uiWorkspace.openSession`、`slots.register` 均保留；跳转依赖的 DOM 属性仍存在。
- 前置依赖 `dsh-better-sidebar` 需使用支持 DSH 0.3.0 的版本（本机 0.35.1 仍提供 `registerTab`）。

## 0.2.6 — 2026-11-27

> 0.2.5 没有单独发布过，它的改动（事件驱动）与 0.2.6 一起在这个版本上线。

### 修复

- **全局检索带时间窗口时慢 10–200 倍。** `search()` 用 `JOIN ... ON` 连接 FTS 与 docs，一旦 `WHERE` 里出现 `d.mtime >= ?`，SQLite 就改用手边的 `docs_by_time(kind, mtime)` 索引驱动，再逐行回 FTS 验证——FTS 先收窄候选的优势被完全浪费，`MATERIALIZED` 也挡不住（它在 CTE 层，管不了 join 顺序）。

  实测同一份索引搜「配置」：7 天窗口 851 ms、30 天窗口 2809 ms。`JOIN ... ON` 换成 `CROSS JOIN`（SQLite 对它不重排连接顺序）并把连接条件挪进 `WHERE` 后，分别是 **11 ms / 15 ms**，结果行数一致（154 / 747）。搜「插件」30 天从 1739 ms 降到 6 ms。

  单会话检索一直没受影响：`docs_by_session(kind, session, seq)` 能把条件收窄到一个会话，计划本来就是对的。所以这个坑从 0.2.0 换 SQLite 起就存在，只是没暴露。

- `countsBySession` 从全表 `GROUP BY session` 收窄到只统计命中涉及的会话：1455 个 → 一次检索 24 个，5.4 ms → 0.5 ms，逐会话比对结果一致。

### 变更

- 计数位的两段等待分开显示：请求在飞是「搜索中…」，后端真在读会话（冷启动、或第一次切到工具输出）是「建索引…」。之前两者都叫「索引中…」，看起来像每次搜索都在重建索引。

## 0.2.5 — 2026-11-27

### 变更

- **索引新鲜度改为事件驱动，检索路径上不再做任何全量对齐。**

  0.2.4 及之前，每次搜索只要距上次对齐超过 1.5 秒就会触发一次 `build()`，而 `build()` 第一步是 `sessionPersistence.list()`——把每个会话目录扫一遍、开 zstd 流读首行 header。本机 1509 个会话实测 0.57 秒（热缓存），加上其余开销，用户感知 2–3 秒。表现出来的现象很怪：清空输入框立刻重搜很快，Esc 退出隔几秒再搜又要等，看上去像索引没持久化。

  - 改为订阅宿主的 `session/event` / `session/created` / `session/disposed`，把变了的会话 id 记进脏队列，2 秒防抖后只对这几个会话做 `stat` + 增量读。成本与会话总数无关。
  - 检索路径上只剩一件事可能等：索引还没建过（冷启动、或第一次切到「工具」）。
  - 删掉 `refreshSession`（职责被脏队列接管）、`BUILD_MIN_INTERVAL_MS`、`LIST_TTL_MS`，以及 `snapshotsFor` 的清单缓存。`list()` 现在只在启动全量里调一次。
  - 会话离开存储时，脏队列那一轮会把它从索引摘掉，不必等下次重启。

### 注意

- `session/created` 的监听器**同步抛出会否决那次会话创建**并把创建回滚，所以 `markDirty` 整个函数体包在 try/catch 里。
- 启动全量仍然保留：`session/event` 不对已存在的会话重放（"Seed events never publish"），进程启动前的写入只能扫一遍。

## 0.2.4 — 2026-11-25

### 修复

- **切「正文 / 工具」之后结果串台**：从工具检索切回正文时，工具命中还挂在正文结果里，两批内容混在一起。原因是切模式只换了选中项，而重搜要等 debounce 加一次往返；这期间 `result` 还是旧模式那一份，它自身又不记录属于哪个模式，渲染层无从判断该不该用。
  - `result` 现在带 `mode`。服务端本来就在返回 `mode: kind`，客户端之前把它丢掉了。
  - `effective` 里 `result.mode` 与当前 `mode` 不符时整份返回空。计数、结果列表、↑↓ 导航都读 `effective`，一处拦住就全对。
  - 切模式的点击里立即清空 `hits`/`groups` 并置 `loading`，计数走「索引中…」，而不是先闪一下旧列表再换。同时重置选中项、展开组、全量缓存与正文高亮。

### 已知

- 快速连续输入时，先发出的请求可能后到并覆盖结果：只清了 debounce 的 timer，没有 abort 已发出的 fetch，也没有请求序号校验。未修。

## 0.2.3 — 2026-11-25

### 修复

- **全局检索只显示一小部分命中，其余会话的命中完全点不到**。两组错误叠加：
  - `search()` 给每个会话算的 `from` 用了 `groups.length`（组序号），不是「已排好的条数」。实测 8 个组算出的区间 Σ(to-from) = -1、max(to) = 5，前端按 `hits.slice(from, to)` 铺结果时区间重叠或倒挂，62 条命中只铺出 9 条。
  - 补查询按 `mtime DESC` 跨组排序，同一个会话的两行会被别的会话隔开（实测组内不连续），所以「一个组 = 一段连续区间」这个前提本身不成立。
  - 现在拿到行后按分组顺序重新聚簇、`from/to` 改用累计条数。6 个查询 + 5 个边界（当前会话内 / 角色筛选 / 时间窗口 / 无命中 / 工具输出）复验：区间全部连续、组内同源、`hits` 全覆盖。
- 组标题右侧的「N 处」与展开内容此前可能不属于同一个会话，一并随之修正。

### 新增

- `package.json` 声明 `engines.dsh: ">=0.2.2-rc.1 <0.3.0-0"`。DSH 的插件兼容性检查优先读这个字段（缺省才回退到 `peerDependencies`），装错版本会在安装/启动时直接拒绝，而不是加载后静默退化。
- 上界写成 `0.3.0-0` 而不是 `0.3.0`：`<0.3.0` 在 `includePrerelease` 下会放行 `0.3.0-rc.1` 这类预发布版。

### 验证

- 在 DSH 0.2.2-rc.5 上实测四条链路：宿主半加载与 `/session-search`（1313 会话 / 14163 行正文 / 33827 行工具输出）、前端模块加载、当前会话内就地跳转（`CSS.highlights` 有 Range）、全局检索的侧栏预览 tab。
- 逐项核对宿主契约，rc.1 → rc.5 之间未变：`sessionPersistence` 的 `list/stat/open/read/close`、`webServer.register`、`connection.requestRejection`、`ctx.effect(fn, label)`、`turn/start` / `user/message` / `assistant/message` / `tool/result` 的事件结构、`Snapshot.sizeBytes`、`[data-chat-turn]` / `[data-chat-node-key]` / `[data-chat-call-id]` / `[data-conversation-session]` / `[data-row-key]`、`shell.overlay`、`ctx.sessions.binding`、`ctx.uiWorkspace.openSession`、`ISession.loadThrough`、`ctx.betterSidebar`。

## 0.2.2 — 2026-11-19

### 变更

- 就地跳转阈值由「会话总轮次 100 轮」改为「目标距已加载窗口的距离 ≤ 200 条消息」。宿主的会话历史是分页加载的（一页 200–500 条、无页数上限），`loadThrough` 只在目标已落在窗口内时零成本返回；实测目标在窗口外时拉页要 26.8 秒、DOM 涨 8.5 倍。按总大小一刀切两头都判错——861 轮的会话里跳到第 855 轮几乎零成本，跳到第 10 轮才是灾难。
- 距离只是估算，跳转前额外做一次精确判断（目标元素是否已渲染在 DOM 里，实测 1.4ms），已渲染则直接跳，不受阈值限制。
- **先滚动，再等高亮**：原来要等高亮成功才执行滚动，实测跳转 5.2 秒里大部分耗在等待高亮回调（期间 13 个约 200ms 的长任务）。改为先整块居中、高亮到位后再做字符级校正，端到端从 4.9 秒降到 0.51 秒。
- 高亮的 `MutationObserver` 去掉 `characterData`：原来 `subtree: true` + `characterData` 覆盖整个会话容器，流式输出每变一个 token 都会触发全量重扫。

## 0.2.1 — 2026-11-19

缺前置插件时不再静默降级成「点了没反应」。

### 新增

- 面板搜索栏下方常驻提示条：未检测到 `dsh-better-sidebar` 时说明哪些功能不可用、给出安装命令与重启提示
- 提示只在轮询结束确认拿不到服务后出现，不会在检测期间误报

### 变更

- `dsh-better-sidebar` 在 README 中列为前置依赖（≥ 0.30.0），安装段改为先装依赖再装本插件

### 修复

- npm 上的 0.2.0 与 git tag `v0.2.0` 内容不一致（发布时工作区比 tag 多了几条文档改动），0.2.1 与 tag 对齐

## 0.2.0 — 2026-11-18

索引从「内存快照 + gzip」换成「SQLite + FTS5」，不再常驻内存。

**升级注意**：旧的 `body.json.gz` / `tool.json.gz` 不再读取；索引库首次启动会重建一次。改过 `lib/index.js` / `lib/store.js`，装完必须重启 `dsh web`。

### 新增

- `lib/store.js`：`node:sqlite` + FTS5 落盘索引，中文自建 bigram 分词，`detail=none` + 64 MB 页缓存 + mmap
- 正文与工具输出按 `kind` 分区，工具那份懒建，建好后常驻磁盘而不是常驻内存
- 长消息按 4000 字分块入索引，取消正文 200k / 工具 20k 硬截断；结果行标「xx k · 第 k/m 段」
- 索引构建期间自动重查，不再停在「索引中…」

### 变更

- 查询与上下文路由合并为单个 `/session-search`，用 `op` 区分，鉴权围栏只剩一处
- 消息数超过 300 的会话不再就地跳转，改侧栏预览并在状态栏说明原因（宿主会话视图无渲染虚拟化）
- 方向键「边选边跳」同样按该阈值拦截
- 删除滚动位置快照与还原：跳转后不再回原位
- 会话切换检测由 400 ms 轮询改为 `MutationObserver`（延迟读 + 有限重试）
- 侧栏预览头部固定，按钮文案「打开原会话」改为「会话定位」，进行中改「定位中…」
- 面板按宽度分级让位时，输入框与命中导航优先保留

### 修复

- 侧栏预览只渲染第一条命中（`shell` 少写 rest 参数，展开传参的其余条目被丢弃）
- 搜索框开着时切换会话，结果不跟着更新
- 单个会话打不开会中断整份索引对齐，导致索引永远建不完、`ready` 恒为 false
- 工具命中按 `callId` 定位、折叠展开后高亮丢失（0.1.x 遗留）

### 已知限制

- 单字中文查询 451–575 ms：凑不出 bigram，FTS 用不上，只能全表扫
- 与宿主内部 DOM 属性耦合较深，宿主改动这些属性时表现为静默退化
- 索引体积随语料线性增长（本机 1150 个会话 → 178 MB）
