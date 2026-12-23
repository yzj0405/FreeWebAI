## 1. 缺陷复现与根因确认

- [x] 1.1 沿焦点恢复链（T1 page-loaded / T2 onFocusChanged → 200ms → `MoveFocus(PROGRAMMATIC)`）整理证据链：核对 `commands.rs:754-784`、`App.vue:76-86/544-551/573-575` 与 Microsoft `MoveFocus` 文档语义，产出带 file:line 的根因结论写入本任务注释或 design.md；如环境可行则附加运行日志复现 —— 验证：结论能解释"第一轮可用、导航后第二轮失效、纯浏览器正常"三个现象 （结论已写入 design.md「根因结论」章节；本环境无 GUI 自动化手段未附加运行日志，改以代码证据链 + 平台文档语义，手测交由4.3） <!-- comet-task:e5ab391a-4688-4977-bd85-d56e8fa8805c -->
- [x] 1.2 检查备选根因是否参与复现（Ctrl+点击拦截 `commands.rs:1244-1258`、`on_new_window` 全量 Deny `commands.rs:573-595`）：若证据指向其中之一，按 preset scope 流程处理后再继续 —— 验证：明确记录"排除/纳入"结论及依据 （三者均排除，依据见 design.md「根因结论」；如实测指向 Ctrl+点击路径再重新纳入） <!-- comet-task:68db4ce2-6355-4b42-9d3d-8671084d3eaa -->

## 2. 焦点恢复修复（spec: model-page-focus-management）

- [x] 2.1 `restore_webview_focus` 增加执行时守卫：UI 线程内 `GetFocus()` 判断焦点是否已在模型 WebView 子窗口内（`IsChild`），已持有则跳过 `set_focus()` —— 验证：`cargo check` 通过；守卫命中时无 MoveFocus 调用（代码评审 + 编译） （容器 HWND 经创建时差集登记 `WEBVIEW_CONTAINERS`，销毁时随 unmark 移除；`cargo check`/`cargo build` 退出码0） <!-- comet-task:e0f1d36a-cb79-43ca-8f71-1788754d0ae0 -->
- [x] 2.2 主框架每次导航完成都发射 `webview:page-loaded`（`on_page_load Finished` 回调处，保留首次加载原子标志用途）—— 验证：`cargo check` 通过，连续多次导航均有事件发射 （首次加载仍由轮询发射并保证先 show 后 emit；后续导航在 `on_page_load` 内 spawn 异步发射，不阻塞 COM 回调） <!-- comet-task:a3addfe1-a895-4a29-bad3-b359807ec340 -->
- [x] 2.3 核对前端 T1 过滤逻辑（`App.vue:544-551` 模型 id + `loadVersion` + `loadingModelId`）允许后续导航事件重新调度 `scheduleFocusRestore()` 且不误清切换计时器 —— 验证：连续导航场景下计时器被正确重置/重调度，切换状态机不被破坏 （仅当事件对应状态机目标 `loadingModelId ?? activeModel` 且状态非 idle 时才推进状态机，否则只重新调度焦点恢复） <!-- comet-task:2e78a3d9-c399-4953-b774-a62e7dd682c9 -->
- [x] 2.4 既有恢复语义回归核对：T2/T3/T4 触发点、200ms 延迟、`window.is_focused()` 守卫全部保留 —— 验证：对照 design.md Decision 1/2 逐项检查无遗漏 （`scheduleFocusRestore` 延迟与触发点未改动；Rust 端 `is_focused` 守卫保留，新守卫位于其后、`set_focus` 之前） <!-- comet-task:0dc7b0f8-4747-4e83-9b25-1175e49052ae -->

## 3. 流畅度优化（spec: ui-smoothness）

- [x] 3.1 侧边栏动画 `setInterval(33ms)`（`App.vue:399-411`）改为 rAF 驱动 + ≥1px 变化检测 + `transitionend` 终态同步（含兜底超时）—— 验证：构建通过；toggle 后 WebView 与侧边栏边缘精确对齐；动画期间 IPC 仅在尺寸变化时发送 （`animateWebviewResize` rAF 循环 + 矩形 key 变化检测 + `.sidebar` width `transitionend` 监听 + deadline 兜底；卸载时 `stopWebviewResizeAnim` 清理） <!-- comet-task:fb89147b-61f8-4696-8a59-a142a2fd2c6a -->
- [x] 3.2 逐点移除模型切换固定 sleep（`App.vue:192/258/268/491`），依赖串行队列/`loadVersion`/事件驱动保时序；真实依赖点保留并注明证据 —— 验证：缓存命中切换无人工延时累加，快速连续切换无错页/空白回归 （192/268/491 直接删除；258 为真实依赖"loading overlay 必须先于原生 WebView 绘制可见"，以两帧绘制同步 `nextPaint()` 替代固定 200ms，证据见函数注释） <!-- comet-task:c91d2a5e-b8df-47af-8aff-f7402640e18f -->
- [x] 3.3 `loadedModels`（`App.vue:98-111`）改 `shallowRef` 或非深层镜像 —— 验证：构建通过，切换/淘汰/回退重载行为不变 （该 Map 不参与模板渲染，仅脚本层存在性镜像；vue-tsc + vite build 通过） <!-- comet-task:84f9ea16-7c79-4876-93a5-398e2cfec957 -->

## 4. 构建与验证

- [x] 4.1 Rust：`cargo check`（必要时 `cargo build`）通过 —— 验证：命令退出码 0 （`cargo check` 退出码0；`cargo build` 完整链接退出码0，确认 user32 FFI 符号解析正常） <!-- comet-task:82f4a38c-de9b-4d77-95ca-d4ced1bc2ec7 -->
- [x] 4.2 前端：`vite build` 通过 —— 验证：命令退出码 0 （`npm run build` = `vue-tsc --noEmit && vite build`，退出码0） <!-- comet-task:8b6034f2-d302-4cb0-9ba2-f84e07a9ba58 -->
- [x] 4.3 应用级验证：启动应用，Google 页面多轮问答输入不被打断、Alt+Tab 回来可直接续打；侧边栏动画与模型切换回归正常 —— 验证：手测通过（或记录无法自动化的原因并交由用户验证） （无法自动化原因：本环境无驱动 Tauri 原生窗口完成"输入→回车→再输入"交互的 GUI 自动化工具；手测已交由用户在 Verify 阶段执行） <!-- comet-task:91e69d0f-3400-4e71-9fea-6e22e1f97166 -->
