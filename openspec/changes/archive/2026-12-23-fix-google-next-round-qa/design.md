## Context

见 proposal.md - Why。相关代码事实（证据来自代码探索，file:line 以 v2.0 HEAD c2e98ae 为准）：

- **焦点恢复命令**：`src-tauri/src/commands.rs:754-784` `restore_webview_focus` → UI 线程 `w.set_focus()` → wry `MoveFocus(PROGRAMMATIC)`（同步跨进程 IPC）。Microsoft 文档：Programmatic 模式会把页内焦点**重新分配**给"上次聚焦元素，若无则默认元素"——即它不是无操作，会主动改写 DOM 焦点。
- **前端调度**：`src/App.vue:76-86` `scheduleFocusRestore()` 固定延迟 200ms 后调用；触发点 T1 `webview:page-loaded`（`App.vue:544-551`）、T2 `onFocusChanged`（`App.vue:573-575`）、T3 缓存切换完成（`:231`）、T4 设置关闭（`:516`）。Rust 侧唯一守卫是 `window.is_focused()`（`commands.rs:765`），不感知页内焦点/用户输入状态。
- **page-loaded 只发一次**：加载轮询在首次 `Finished` 后 `break`（`commands.rs:718-738`）；Google 每次回车都是跨文档导航，之后不再有恢复触发。
- **Google 模型**：`url: "https://google.com"`（`config.rs:141-147` / `config/model_web.json:95-101`），搜索/AI 问答为跨文档导航型页面，与 SPA 型聊天页行为不同。
- **注入脚本**：`LINK_INTERCEPT_SCRIPT`（`commands.rs:1244-1258`，仅拦截 `ctrlKey+左键` 点击 `<a>`）与主题/matchMedia 覆盖脚本（`commands.rs:1261-1309`），均无 keydown/focus 监听。
- **流畅度热点**：侧边栏动画 `setInterval(33ms)` → `getBoundingClientRect()` + `invoke('resize_model_webview')`（`App.vue:399-411`，每次 toggle 12-21 次 IPC+布局抖动）；模型切换固定 sleep 10/200/50/10ms（`App.vue:192/258/268/491`，累计 ≥260ms）；`loadedModels` 深层响应式 Map（`App.vue:98-111`）。

## Goals / Non-Goals

**Goals:**

- Google 多轮问答中输入/发送不再被应用侧焦点逻辑打断（对应 spec `model-page-focus-management`）
- 焦点恢复只在真正必要时执行，消除对页内已聚焦输入的抢占与无谓主线程 IPC
- 侧边栏动画、模型切换延迟按 spec `ui-smoothness` 改善

**Non-Goals:**

- 不重构焦点管理整体架构（不引入页面侧焦点上报通道）
- 不修改 `on_new_window` 全量 Deny 策略与 `LINK_INTERCEPT_SCRIPT`（除非 Build 复现明确指向）
- 不处理 `set_webview_theme` 死代码、element-plus 全量引入等无关优化
- 不改模型配置格式、不新增依赖

## Decisions

### Decision 1: 执行时守卫——WebView 已持有焦点则跳过 MoveFocus

`restore_webview_focus` 在 UI 线程执行体开头用 Win32 `GetFocus()` 取当前焦点 HWND，若其为模型 WebView 子窗口自身或其后代（`IsChild`），直接返回不调用 `set_focus()`。

- **为什么**：MoveFocus(Programmatic) 在 WebView 已持有焦点时仍会重写页内 DOM 焦点，这正是"输入框被抢走、下一轮问答失效"的直接机制；守卫同时消除 H2 的无谓同步 IPC。
- **替代方案**：
  - A. 注入脚本上报 `document.activeElement` → 需要页内 IPC + 与导航竞态，复杂且脆弱，弃用
  - B. 直接删除焦点恢复 → 失去"Alt+Tab 回来直接续打"能力，回归 v2.0.10 之前体验，弃用
  - C. 只缩短延迟 → 无法覆盖竞态窗口，治标不治本，弃用

### Decision 2: 每次主框架导航后重新发射 `webview:page-loaded`

`on_page_load` 的 `Finished` 回调改为每次导航完成都发射事件（保留原子标志只用于首次加载判定的既有用途），前端 T1 触发逻辑复用现有 `scheduleFocusRestore()`（已有 `clearTimeout` 防抖，重复触发只重置计时器）。

- **为什么**：修复 H5——跨文档导航后焦点丢失无恢复路径；配合 Decision 1 的守卫，重新武装是安全的（已持有焦点时跳过）。
- **替代方案**：新增独立 `webview:navigated` 事件 → 需要改前端事件过滤与 in-flight 判定，收益重复，弃用（复用现有通道，注意 `loadVersion`/`loadingModelId` 过滤逻辑需允许后续导航事件通过）。

### Decision 3: 侧边栏动画改 rAF 驱动 + 变化检测 + transitionend 终态同步

以 `requestAnimationFrame` 循环替代 `setInterval(33ms)`：每帧读取侧边栏实际宽度，仅当与 WebView 当前 bounds 差异 ≥1px 才发 `resize_model_webview`；监听侧边栏元素 `transitionend` 做一次终态同步并停止循环。

- **为什么**：消除恒定高频 IPC 与每帧 `getBoundingClientRect` 的无条件开销；终态同步保证对齐不回归。
- **替代方案**：仅把间隔放宽到 100ms → 仍是无条件 IPC + 仍有布局抖动，动画更糙，弃用；CSS `transform` 驱动原生子窗口 → WebView2 bounds 无 transform 语义，需引入 composition 层，超范围，弃用。

### Decision 4: 删除模型切换固定 sleep，保留串行队列与过期检查

逐点移除 `App.vue:192/258/268/491` 的固定等待，改为依赖既有 `enqueueModelOp` 串行队列、`loadVersion` 过期检查与事件驱动（`page-loaded`/`load-failed`）保证时序；仅在确有"先隐藏后显示"原子性要求的点保留个位数 ms 级最小等待（如必须，<20ms 并注明原因）。

- **为什么**：这些 sleep 是 v2.0.10 竞态修复时期的补偿性等待，串行队列与版本检查落地后已属冗余人工延迟。
- **风险**：若某点确实承担时序职责，删除后可能出现闪现/错页 → Build 阶段逐点验证，发现真实依赖则保留该点并在任务中注明证据。

### Decision 5: `loadedModels` 改 `shallowRef`（或普通 Map + 独立版本号）

该 Map 不用于模板渲染，仅作存在性镜像；深层响应式无收益只有订阅开销。

## Risks / Trade-offs

- [GetFocus 守卫存在 TOCTOU 窗口] → 守卫判断与 MoveFocus 之间焦点恰好变化，最坏结果是一次多余的恢复调用（与现状相同），不引入新失败模式
- [导航事件改每次发射影响 T1 既有过滤] → 前端按模型 id + `loadVersion` 过滤，需确认后续导航事件不会误清切换计时器；Build 中以连续导航场景验证
- [删除固定 sleep 暴露真实时序依赖] → 逐点删除、逐点回归；发现依赖即保留并记录证据
- [侧边栏 rAF 循环泄漏] → `transitionend` + 兜底超时（≈过渡时长 + 100ms）双保险终止
- [根因假设未经 GUI 复现确认] → Build 首项任务产出证据链（代码级证据 + 可行时的日志复现）；若证据指向备选根因（拦截脚本/on_new_window），按 preset scope 流程处理

## Migration Plan

无数据/配置迁移。回滚 = revert 单次提交。

## Open Questions

- Google 具体复现路径（AI Mode 对话 vs 普通搜索结果页追问）以 Build 实际复现为准；两种路径均落在同一焦点链上，不改变本设计。

## 根因结论（Build 阶段证据链，任务1.1/1.2）

**主根因（H1+H5 组合，代码级证据）**：

1. **焦点抢占（H1）**：`restore_webview_focus`（`commands.rs` restore 命令）无条件执行 `w.set_focus()` → wry `controller.MoveFocus(COREWEBVIEW2_MOVE_FOCUS_REASON_PROGRAMMATIC)`（`wry-0.55.1/src/webview2/mod.rs:1493-1497`）。Microsoft 文档：Programmatic 模式把页内焦点**重新分配**给"上次聚焦元素，若无则默认元素"。触发点 T1（`webview:page-loaded`，`App.vue` 事件监听）/T2（`onFocusChanged`）在窗口/导航焦点过渡期调度，200ms 后执行时若"上次聚焦元素"已因跨文档导航过期，焦点落到默认元素（body）——用户已输入的第二轮内容停在输入框里但焦点被抢走，**回车/继续输入全部失效**，与"输入内容后无法进行下一轮问答、纯浏览器正常"三现象吻合。
2. **导航后无恢复路径（H5）**：`webview:page-loaded` 原先每个 WebView 只发射一次（轮询任务首次 `Finished` 后 `break`，`commands.rs` 加载轮询）；Google 每次回车都是跨文档导航，之后既不重发事件也不再有任何焦点恢复调度，WebView2 若在导航中丢失键盘焦点则永久丢失（直到手动 Alt+Tab 往返）。
3. **无谓主线程 IPC（H2）**：MoveFocus 是同步跨进程调用，在 Google 这类最重页面加载期执行会卡住 UI 线程（项目 `commands.rs`/`lib.rs` 注释已两次记录该类卡死）。

**修复对应关系**：守卫（GetFocus/IsChild，焦点已在模型 WebView 内则跳过）消除 H1/H2；每次导航重发 `webview:page-loaded`（前端按状态机目标过滤）消除 H5。

**备选根因排除（任务1.2）**：
- `LINK_INTERCEPT_SCRIPT`（`commands.rs` LINK 常量）：仅在 `ctrlKey && button===0` 且祖先为 `<a>` 时拦截，普通键入/发送不经过 click+Ctrl 路径 → **排除**（若实测复现依赖 Ctrl+点击再重新纳入）。
- `on_new_window` 全量 Deny：仅在页面发起新窗口请求（target=_blank/window.open）时触发，常规问答轮次不依赖 window.open；且其副作用（main_win.set_focus → T2）已被守卫覆盖 → **排除**。
- matchMedia/主题注入脚本：不监听 keydown/focus，不阻止默认行为 → **排除**。
- UA/权限/剪贴板：无 user_agent 覆盖、无键盘监听代码 → **排除**。

**复现方式说明**：本环境无 GUI 自动化手段驱动 Tauri 窗口完成"输入→回车→再输入"的人机交互，故未附加运行日志复现；结论基于上述可复查的代码证据链（file:line + 平台文档语义），实际手测验证交由任务4.3/用户在 Verify 阶段完成。
