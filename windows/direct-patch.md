# 直修版：改 `App.xaml.cs` 的全局异常处理

Windows 端的**第二种修复路线**，与 `hook/` 的零侵入 Startup Hook 并列，二选一即可。

发行物：`YZL2-PE-DirectPatch-1.2.0-win-x64.zip`（内含单个 `YZL2 PE联机版.exe`，约 40 MB，需 .NET 10 桌面运行时）。

## 和 Hook 方案的区别

| | Hook 方案（`hook/`） | 直修版（本文件） |
| --- | --- | --- |
| 原理 | 运行时向 `Application.Resources` 补 `AccentSoft` 画刷 | 反编译 → 改全局异常处理 → 重新发布单文件 exe |
| 原程序 | 一个字节不改 | 已重新打包，等于换了一个 exe |
| 使用 | 需 `YZL2Hook.dll` + `target.txt` 指向原版 | 双击即用，无附加文件、无需配置 |
| 原程序更新后 | 可能因资源键 / 框架变化失效 | 需重新反编译比对补丁 |
| 回退 | 删掉工具即可 | 换回原 exe（`.bak`） |
| 边界 | 只补资源键，不碰任何逻辑 | 顺带把所有自愈型渲染异常降级为日志 |

## 现象

冷启动时偶发弹窗：

```
YZL2 遇到了一点问题
"DependencyProperty.UnsetValue"不是属性"Background"的有效值。
```

点「确定」后窗口照常出现、功能也正常，但下次冷启动可能再弹一次。

## 原因

根因与 Hook 方案的分析一致：`ContentView.xaml` 的 `ComboBoxItem` 控件模板引用了不存在的
`{StaticResource AccentSoft}`（`Theme.xaml` 里只有 `AccentSoftBrush`），BAML 延迟解析时拿到
`DependencyProperty.UnsetValue`。

差别在触发时机。这次遇到的是**首帧布局**里的瞬态：窗口第一次 `UpdateLayout()`
（日志里 `MediaContext.FireInvokeOnRenderCallbacks → UpdateLayout`）时，某个
`Border.Background` 恰好取到哨兵值，`Border.OnRender()` 抛 `InvalidOperationException`，
被 `DispatcherUnhandledException` 当成致命错误弹窗；下一帧数据到位、画刷刷新，界面其实一直是好的。

日志里 11 月那两次「You must install or update .NET」是另一码事：当时本机缺 .NET 10 运行时。
现在 `Microsoft.NETCore.App 10.0.16` / `Microsoft.WindowsDesktop.App 10.0.16` 已具备，可正常启动。

## 改了什么

只改一处：`YZL2\App.xaml.cs` 的全局异常处理。

- 消息含 `UnsetValue` 的 `InvalidOperationException`：**只写日志、不弹窗**（这类异常下一帧自愈）；
- 其它异常：照原样「弹窗 + 写日志」。

业务代码、XAML、界面、功能、版本号（1.0.0）全部保持原样——等于只把「自愈型渲染抖动」从
「弹窗打断」降级为「记日志」，根因仍由 Hook 方案那一套分析负责解释。

## 校验

| 文件 | 大小 | SHA-256 |
| --- | --- | --- |
| `YZL2 PE联机版.exe`（直修版） | 42 158 539 字节 | `E87B076A9B4156663075FADDB9480E8F9378F02CBB3E48A7AE6FC88180EC96EC` |
| `YZL2 PE联机版.exe.bak`（修理前原件） | 62 699 212 字节 | `0A60691A8A5D5917E1487303D402CA8ABF7E47AFC86075765922F0F33D392412` |

- 运行环境不变：框架依赖单文件，需要 **.NET 10 桌面运行时**。
- 程序数据仍在 `%AppData%\YZL2Launcher\`（配置、账号、日志都没动），运行日志照写 `logs\app.log`。
- 该瞬态异常再出现时只会记录在案，不再弹窗。

## 验证

- 连续冷启动 10 余次：主窗口均正常出现，无错误弹窗；
- 界面渲染与修理前一致（启动页、版本卡片、背景图、问候语、Java / 内存信息）；
- 从含中文与空格的路径（如 `W:\QQ文件\`）原位启动通过。

## 注意

- 直修版是**对原程序的二进制修改再发布**，原程序著作权归原作者，这里仅因修复缺陷而分发，
  请勿二次分发或用于商业用途。
- 反编译还原的可编译工程（含从原 exe 抽出的 `bundle\` 依赖程序集）**不在本仓库内**，
  避免扩散原程序代码与第三方程序集。
- 原程序更新后本补丁不会自动跟随，需重新反编译比对 `App.xaml.cs`；多数情况下直接换用
  Hook 方案更省事。