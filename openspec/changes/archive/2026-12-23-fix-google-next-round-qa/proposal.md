## Why

FreeWebAI 内嵌的 Google 页面（`https://google.com`）在输入第一轮内容后，无法继续进行下一轮问答——后续输入/发送无响应或输入框失焦，而同一页面在系统浏览器中完全正常，说明是应用侧干扰。初步根因指向焦点恢复链：`restore_webview_focus` 的 `MoveFocus(PROGRAMMATIC)` 会重新分配页内 DOM 焦点（导航后可能落到 body），且 `webview:page-loaded` 每个 WebView 只发射一次，跨文档导航（Google 每次回车都是一次真实导航）后没有恢复路径。同时应用存在可感知的流畅度问题（侧边栏动画期间 33ms 高频 IPC + 布局抖动、模型切换路径 ≥260ms 人工固定等待），需一并优化。

## What Changes

- **修复焦点恢复抢占页内输入**：`restore_webview_focus` 执行前先检测模型 WebView 是否已持有键盘焦点，已持有时跳过 `MoveFocus`，避免把用户正在使用的输入框焦点重新分配掉（根因候选 H1，Build 阶段复现确认）
- **导航后重新武装焦点恢复**：主框架每次导航完成都重新触发恢复调度（扩展/复用 `webview:page-loaded` 通道），修复跨文档导航后键盘焦点丢失且无任何路径可恢复的问题（根因候选 H5）
- **降低焦点恢复的主线程压力**：减少不必要的同步跨进程 `MoveFocus` 调用（页面繁忙时会卡住 UI 线程，根因候选 H2）
- **侧边栏动画流畅化**：以 rAF/变化检测驱动替代 33ms `setInterval` 高频 IPC，`transitionend` 终态同步兜底
- **消除模型切换人工延迟**：删除切换路径中 ≥260ms 的固定 `sleep`（保留必要最小同步等待）
- **响应式开销微优化**：`loadedModels` 从深层响应式 Map 改为非深层引用

## Capabilities

### New Capabilities

- `model-page-focus-management`: 模型页面的键盘焦点管理——焦点恢复不得抢占页内已聚焦的输入、跨文档导航后键盘输入必须可恢复
- `ui-smoothness`: 界面交互流畅度——侧边栏动画期间 WebView 平滑跟随、模型切换无人工固定等待

### Modified Capabilities

（无现有 spec 需要修改）

## Impact

- **Rust 后端**：`src-tauri/src/commands.rs`（`restore_webview_focus` 守卫、导航完成事件发射）
- **Vue 前端**：`src/App.vue`（焦点恢复调度、侧边栏动画循环、模型切换固定 sleep、`loadedModels`）
- **依赖**：无新增依赖
- **API**：无 Breaking Change，无接口/配置格式变更
- **备选根因（仅当复现指向时才修改）**：`LINK_INTERCEPT_SCRIPT`（Ctrl+点击拦截）、`on_new_window` 全量 Deny（`window.open` 返回 null）
