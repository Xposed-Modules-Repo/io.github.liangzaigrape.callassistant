# 接听助手 · CallAssistant

当前版本 **1.2.2**，内部版本码 5。补齐 HyperOS 缺失的「接通后自动免提」，并把自动接听做成毫秒级可调。

面向小米 HyperOS 的 LSPosed 模块，使用现代 **libxposed API 102**。包名 `io.github.liangzaigrape.callassistant`，作用域 `com.android.incallui`（系统通话界面服务）。

## 功能

| 功能 | 说明 |
|------|------|
| 自动接听来电 | 来电响铃后按设定延迟自动接听，延迟支持**毫秒级自定义**（0 ~ 600000 ms） |
| 接听自动免提 | 接通后自动切换到扬声器（免提）模式，**实际生效**（真扩音，非仅图标变化） |
| 一键生效 | App 内「重启电话界面」按钮，root 授权后自动结束 InCallUI 进程使配置立即生效，无需重启手机 |
| 运行状态可视化 | 显示 Root 授权状态、LSPosed 服务连接状态、模块已注入的进程列表 |
| 跨版本动态适配 | 用 DexKit 按**字符串特征**（而非类名/方法名）定位混淆方法，HyperOS 升级后仍可适配 |

界面基于 **miuix** 0.9.5 构建，为 MIUI 风格。

## 安装与使用

1. 从 [Releases](https://github.com/Xposed-Modules-Repo/io.github.liangzaigrape.callassistant/releases) 下载 APK 安装
2. 在 **LSPosed** 中启用本模块，并**勾选 `InCallUI`** 作用域
3. 打开 App，按需开启「自动接听来电」「接听时自动免提」，设置延迟毫秒数
4. 点击「重启电话界面使修改生效」（需 Root）

> ⚠️ 改动配置后需让 `InCallUI` 进程重载才能生效，点 App 内对应按钮即可，无需重启手机。

## 宿主适配与验证

| 宿主 | 包名 | 验证范围 |
| --- | --- | --- |
| 小米 17 Pro Max / Android 17 / HyperOS OS4.0.10.0 | `com.android.incallui` | 本机实测通过：来电弹窗 → 延迟自动接听 → **自动切扬声器（实际扩音）** 全链路验证；含毫秒延迟自定义、root 一键重启作用域、配置持久化验证 |

**测试范围说明**：以上验证**仅由作者一人、在自己这一台设备上完成**。其他机型与 HyperOS 版本**未经验证**。

本项目依赖系统内部类与方法（通过 DexKit 特征定位），**跨版本 / 跨机型的兼容性无法保证**。遇到问题请附 `adb logcat -s CallAssistant` 日志反馈。

## 技术实现

| 环节 | 方案 |
| --- | --- |
| 来电检测 | `CallList.getIncomingCall()` + 500ms 轮询兜底（模块注入有数百毫秒延迟，会漏掉首次事件） |
| 执行接听 | `TelecomAdapter.answerCall(id, 0)`（HyperOS 上验证可用的唯一路径） |
| 开启免提 | 显式 `TelecomAdapter.setAudioRoute(ROUTE_SPEAKER)` 真正下发路由请求 + `AudioModeProvider.setAudioMode()` 同步 UI 状态 |
| 免提时机 | 轮询等待 telecom 层 `state == ACTIVE` 后触发，失败最多重试 12 次 |
| 配置共享 | LSPosed **Remote Preferences** 跨进程共享，无需 root 写文件 |
| 作用域重启 | `kill -9` + `cmd package unstop`（**不可**用 `am force-stop`，会导致来电界面不弹出） |

## 源码

完整源码、构建说明与致谢见 **[源码仓库](https://github.com/Liangzaigrape/io.github.liangzaigrape.callassistant)**。

本项目**全部代码由 AI 模型编写**，作者负责需求定义、实机测试与最终决策。

## 开源协议

基于 **Apache License 2.0** 开源。

> ⚠️ 本项目通过 Xposed 框架修改系统应用行为，属于"折腾"范畴，请自行评估风险。
> 使用本项目造成的一切后果由使用者自行承担，与作者及开源项目无关。与小米官方无关，非官方项目。
