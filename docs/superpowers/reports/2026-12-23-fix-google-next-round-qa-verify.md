# 验收报告：fix-google-next-round-qa

## 验收结论

**通过（含一项已记录的待办偏差：应用级手测交由用户在归档确认前执行）。**

### Spec 验收对照（spec: model-page-focus-management）

| 需求/场景 | 实现 | 结论 |
| --- | --- | --- |
| 焦点恢复不得抢占已持有焦点的页面 | `restore_webview_focus` 主线程闭包内 `GetFocus()` + `IsChild(容器, 焦点)` 守卫，命中即跳过 `set_focus()`（`commands.rs` restore 命令） | ✅ 满足 |
| 场景：页面输入框聚焦期间触发恢复 | 守卫命中 → 不调用 MoveFocus → 页内 DOM 焦点不被重新分配 | ✅ 满足 |
| 场景：主窗口持有键盘焦点时正常恢复 | 焦点不在容器内 → 守卫放行 → `set_focus()` 移交焦点 | ✅ 满足 |
| 主框架导航后键盘输入可恢复 | `on_page_load` 每次导航完成重新发射 `webview:page-loaded`（仅当前目标模型，先确保可见再发射）；前端重新调度 `scheduleFocusRestore()` | ✅ 满足 |
| 场景：Google 回车搜索后的第二轮输入 | 导航事件 → 200ms 恢复调度 → 守卫按焦点归属决策，存在自动恢复路径 | ✅ 满足 |
| 场景：连续多次导航均重新武装 | 每个 `Finished` 导航都发射（不再一次性 `break` 语义） | ✅ 满足 |
| 焦点恢复不得阻塞主线程于繁忙页面 | 已持有焦点时完全跳过同步 MoveFocus 调用 | ✅ 满足 |

### Spec 验收对照（spec: ui-smoothness）

| 需求/场景 | 实现 | 结论 |
| --- | --- | --- |
| 侧边栏动画期间 WebView 平滑跟随 | `animateWebviewResize` 改 rAF 驱动 + 矩形 key 变化检测（≥1px 才发 IPC）+ `.sidebar` width `transitionend` 终态同步 + deadline 兜底；卸载清理 | ✅ 满足 |
| 场景：折叠/展开动画的最终对齐 | transitionend 与 deadline 双路径均执行终态 `resizeWebviewOnly()` | ✅ 满足 |
| 场景：动画期间的更新节奏 | 无恒定 33ms 定时器；仅尺寸实际变化时发送，次数 ≤ 动画帧数 | ✅ 满足 |
| 模型切换无人工固定等待 | 10/50/10ms 三处删除；200ms 真实依赖（overlay 绘制）以 `nextPaint()` 两帧同步替代（约 32ms）；串行队列与 `loadVersion` 过期检查保留 | ✅ 满足 |
| 场景：缓存命中切换的响应延迟 | 固定 sleep 累计 ≥260ms 已消除，时序仍由串行队列保证 | ✅ 满足 |
| 场景：快速连续切换的时序正确性 | 未改动 `enqueueModelOp`/`loadVersion`/事件过滤核心（仅收紧状态机推进条件），无竞态回归引入 | ✅ 满足 |

## 证据引用

- 任务完成记录：`openspec/changes/fix-google-next-round-qa/tasks.md`（12/12，含各任务验证证据）
- 根因证据链：`openspec/changes/fix-google-next-round-qa/design.md`「根因结论」章节（file:line + Microsoft MoveFocus 文档语义 + 备选根因排除依据）
- 构建证据：`cargo check` / `cargo build`（完整链接，确认 user32 FFI）/ `npm run build`（vue-tsc + vite）均退出码0，于 Verify 阶段复跑
- OpenSpec 校验：`openspec validate --strict` 退出码0
- 交付 diff：`src-tauri/src/commands.rs`（+114/-区域）、`src/App.vue`（+117/-区域），共2个交付文件（未超过 hotfix 4 文件范围评审阈值）

## 审查结论

- **独立审查**：hotfix 预设 `review_mode: off`（Runtime configuration），按配置跳过独立审查——此省略按要求记录。
- **Verify 整合审查（当前会话完成）**：对最终 diff 逐行审查，将两份 spec 的全部验收场景映射到实现；审查中发现首载快速重定向可能产生"第二个 Finished 事件先于轮询 show"的时序边界，已补强为「仅当前模型：先确保可见再发射」（`commands.rs` on_page_load），复检 `cargo check`/`cargo build` 通过。
- 安全性：FFI 仅调用 user32 标准 API（GetFocus/IsChild/FindWindowExW），句柄经登记管理、销毁时清理，无新增依赖、无接口变更。

## 已接受的偏差

1. **应用级手测 not-run**：本环境无驱动 Tauri 原生窗口完成"输入→回车→再输入"交互的 GUI 自动化工具。依据已批准任务4.3的验证条款（"记录无法自动化的原因并交由用户验证"），记录原因并将手测移交用户，**建议在归档确认前执行**（走查页：`walkthrough.html`）。
2. **独立审查省略**：按 hotfix 预设 `review_mode=off` 执行，非缺陷。

<!-- comet-check-results -->

| Check | Result | Notes |
| --- | --- | --- |
| cargo check (src-tauri, 守卫+导航重发+时序补强后复检) | passed | 退出码0，增量2.39s |
| cargo build (src-tauri, debug 完整链接) | passed | Verify 阶段复跑，退出码0（16.36s），user32 FFI 符号链接正常 |
| npm run build (vue-tsc --noEmit + vite build) | passed | Verify 阶段复跑，退出码0（6.18s），1607 modules |
| openspec validate --strict | passed | 退出码0；tasks 12/12 完成 |
| 应用级手测（Google 多轮问答 + Alt+Tab 续打 + 侧边栏动画 + 模型切换回归） | not-run | 环境无 GUI 自动化手段；按已批准任务4.3条款记录原因并交由用户在归档确认前手测 |
| 独立代码审查 | not-run | hotfix 预设 review_mode=off 按配置跳过；Verify 整合审查由当前会话完成（结论见 verification-report.md） |

<!-- /comet-check-results -->
