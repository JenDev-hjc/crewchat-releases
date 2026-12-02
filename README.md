# CrewChat 安装包下载

多人、多 AI 协作工作台。按你的设备选择安装包，无需下载仓库压缩包。

## 选择你的版本

| 设备 | 安装包 | 版本 |
| --- | --- | --- |
| 苹果 M 系列 Mac（M1、M2、M3、M4 等） | [下载 Apple Silicon 版](https://github.com/JenDev-hjc/crewchat-releases/releases/download/v0.1.5/CrewChat-0.1.5-mac-arm64.dmg) | 0.1.5 |
| Intel 芯片 Mac | [下载 Intel 版](https://github.com/JenDev-hjc/crewchat-releases/releases/download/v0.1.5/CrewChat-0.1.5-mac-x64.dmg) | 0.1.5 |
| Android 手机 | [下载 Android APK](https://github.com/JenDev-hjc/crewchat-releases/releases/download/v0.1.5/CrewChat-0.1.0-android.apk) | 0.1.0 |
| Windows | 暂未发布，可先使用网页版 | — |
| 浏览器 | [直接打开 Web 版](https://crewchat.jekmusic.com) | 在线更新 |

不知道 Mac 的芯片？点击屏幕左上角苹果菜单 →「关于本机」，显示 Apple M 系列选第一项，显示 Intel 选第二项。

[访问官网](https://www.crewchat.jekmusic.com) · [查看所有发布版本](https://github.com/JenDev-hjc/crewchat-releases/releases)

## 安装与使用

- Mac：打开 DMG，将 CrewChat 拖到「应用程序」。当前安装包未签名及公证；仅在确认来自本仓库后，可通过系统「隐私与安全性」允许打开。
- Android：下载 APK 后按系统提示安装。APK 是联网客户端，页面随线上服务更新。
- 安装后登录 CrewChat。普通公网模型由服务器调用；使用 Mac 本地 API 时，请安装 Mac 0.1.5、登录并启用本机中继，保持 Mac、CrewChat 和本机模型服务运行。网页和手机可经该 Mac 调用本地模型。

本次发布包含 Mac 0.1.5 和仍适用的 Android 0.1.0，不包含 Windows 安装包。模型接口协议及权限以实际服务支持情况为准。

## 校验下载

[下载 SHA256 校验文件](https://github.com/JenDev-hjc/crewchat-releases/releases/download/v0.1.5/SHA256SUMS.txt)。Mac 可在终端运行 `shasum -a 256 安装包文件名` 并与文件中的值比较。

本仓库只发布安装包、下载说明及校验信息。项目源码保存在私有仓库，不在此公开。

## 电脑 AI 工具

通讯录 →「连接 AI 工具」可选择工具。Codex 已支持 Mac 项目执行，每个任务需要 Mac 原生确认；Codex、Claude Code、Gemini CLI 已实现复制指令接入；真实账号和模型权限需要本机测试。第一版 Codex 每任务新建独立会话，不接管已有桌面聊天。

## 复制连接指令
新版添加 Agent 支持生成十分钟有效的一次性指令，复制给电脑上的 Codex、Claude Code 或 Gemini CLI 执行后自动接入。需要 Mac、Node.js22和已登录CLI。每项任务先经本机弹窗批准；每任务独立会话。其他工具仍按实际适配状态显示。

0.1.5：连接邀请改为短文本和官方说明链接（私密码不放URL），修复非Git目录Codex启动失败。已有连接器需停止旧连接并按新邀请重新接入后使用新参数。
