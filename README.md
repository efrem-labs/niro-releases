# NIRO 0.5.0 · Meet nia, your personal AI assistant

[中文说明](#中文说明) · [Website](https://niro.efremlee.com/) · [App Store](https://apps.apple.com/app/niro/id6815434350?pt=129428589&ct=niro_github&mt=8) · [Download Bridge for Mac](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-473.dmg)

[![NIRO and nia — Pick up your AI chats on iPhone](assets/img/nia-050/share.jpg)](https://niro.efremlee.com/)

**iPhone 0.5.0 preview** · The nia features shown here require NIRO 0.5.0 on iPhone and a model or agent configured on your computer. The public App Store version is still 0.4.0.

## One idea, two conversations

A radio picks up tomorrow’s news. Ask nia to write a missing person alert for your game. Then give it a twist. The person who’s missing is the one listening.

Two agents have a conversation called *Midnight Radio*. Pick the OpenCode thread, review the message and send it back to that conversation. Follow the task on your phone, open a notification to see the reply, or ask another agent for a second opinion. Open **Models & services** to see what answered.

| Write the opening | Choose the thread | Ask another agent | Check the model |
| :---: | :---: | :---: | :---: |
| ![Write the opening](assets/img/nia-050/en-0.png) | ![Choose the thread](assets/img/nia-050/en-1.png) | ![Ask another agent](assets/img/nia-050/en-2.png) | ![Check the model](assets/img/nia-050/en-3.png) |

## Niro Bridge for macOS, Windows and Linux

| System | Bridge 0.5.0 | Where to start |
| --- | --- | --- |
| Mac · Apple silicon · macOS 13+ | [Download DMG](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-473.dmg) · [SHA-256](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-473-r2.txt) | Install the signed, Apple-notarized app and pair from the menu bar. |
| Windows · ARM64 / x64 | [ARM64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-473-win-arm64.zip) · [x64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-473-win-x64.zip) (unsigned ZIP) | Manage connections from the system tray and choose a window for desktop actions. |
| Linux · Debian arm64 / amd64 | [arm64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.473-2_arm64.deb) · [amd64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.473-2_amd64.deb) (DEB) | Hand off tasks and use browser actions. Desktop control depends on the display server. |

Build 473 · [SHA-256](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-473-r2.txt) for all five installers. After automatic login on Linux, choose **Unlock login keyring** in NIRO when prompted.

### Pair your iPhone

1. Start Bridge and your preferred agent or model. Connect both devices to the same local network and approve the pairing on your computer.
2. Choose a conversation in the workspace or ask nia to find it. Check the agent and the destination before sending.
3. Away from home, keep the computer awake and Bridge running. Connect both devices over a private network such as Tailscale. Keep Bridge off the public internet.

Desktop actions require permission and an unlocked computer. Keep NIRO connected in the foreground for interactive approvals. Notifications depend on your setup and delivery. Model providers may charge for use. [Setup guide](https://niro.efremlee.com/download/) · [Privacy](https://niro.efremlee.com/privacy/)

### Agent support

Available actions depend on the integration, platform and permissions. Check the specific conversation in NIRO.

| Agent | Integration notes |
| --- | --- |
| OpenCode | Verified bidirectional session continuation and supported phone approvals. |
| DeepSeek Harness | Verified bidirectional session continuation · supported approvals via local companion. |
| Hermes | Verified bidirectional sessions and separate personas · interactive phone approvals are not available. |
| Qwen Code | CLI integration · desktop-native live synchronization and approvals are not fully supported. |
| Kimi Code | Local ACP integration · desktop-native live synchronization is not fully verified. |
| MiMo Desktop | Access existing sessions · native session creation, cancellation and approvals are not available from the phone. |

Workspace browsing, file reading, attachments, model selection and session removal vary by provider. Agent API keys and model configuration remain on the computer.

### DeepSeek Harness on Mac

For DeepSeek Harness, Niro uses a small companion plugin in your Harness desktop profile. Install it by running the installer bundled inside Niro Bridge and then restarting DeepSeek Harness:

```bash
node "/Applications/Niro Bridge.app/Contents/Resources/harness-plugin/install.cjs"
```

The installer only adds or updates Niro's own entry in that profile, keeps a backup, and is safe to re-run. The companion talks to Niro Bridge over an owner-only Unix socket. Harness keeps its own approvals and sandbox. Other Harness profiles are not touched.

## 中文说明

**认识 nia，你的个人 AI 助理。** 离开电脑，也能在 iPhone 上找到刚才的对话，接着交代任务，查看进度和回复。以下功能需要 iPhone 版 NIRO 0.5.0 和电脑上已配置的模型或智能体。iPhone 新版目前为预览版，App Store 公开版仍为 0.4.0。

### 用《午夜电台》试一次任务交接

电台收到了明天的新闻。请 nia 写一段寻人启事，再加一个反转——收音机前的听众，正是要找的人。

如果两个智能体都有名为《午夜电台》的对话，选中 OpenCode 的那一条，核对内容再发回原会话。收到通知后点开任务，就能接着看回复。想听听别的意见，可以从加号菜单邀请其他智能体。想知道谁回答了你，打开「模型与服务」就能查看来源。

| 先聊一个点子 | 选对原会话 | 邀请其他智能体 | 查看模型来源 |
| :---: | :---: | :---: | :---: |
| ![先聊一个点子](assets/img/nia-050/zh-Hans-0.png) | ![选对原会话](assets/img/nia-050/zh-Hans-1.png) | ![邀请其他智能体](assets/img/nia-050/zh-Hans-2.png) | ![查看模型来源](assets/img/nia-050/zh-Hans-3.png) |

### 三个平台上的 Niro Bridge

| 电脑系统 | 0.5.0 进度 | 使用方式 |
| --- | --- | --- |
| Mac · Apple 芯片 · macOS 13 及以上 | [下载 DMG](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-473.dmg) · [校验值](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-473-r2.txt) | 安装包已签名并通过 Apple 公证，从菜单栏配对。 |
| Windows · ARM64 / x64 | [ARM64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-473-win-arm64.zip) · [x64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-473-win-x64.zip)（未签名 ZIP） | 在系统托盘管理连接，指定允许操作的窗口。 |
| Linux · Debian arm64 / amd64 | [arm64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.473-2_arm64.deb) · [amd64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.473-2_amd64.deb)（DEB） | 支持任务交接和浏览器操作，桌面控制取决于显示服务。 |

构建 473 · 五个安装包共用一份[SHA-256](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-473-r2.txt) 校验清单。Linux 自动登录后如提示密钥环锁定，请在 NIRO 里点「解锁登录密钥环」。

首次配对时让手机和电脑连入同一局域网，在电脑上允许连接。外出时让电脑保持唤醒，运行 Bridge，通过 Tailscale 等私有网络连接。请勿把 Bridge 端口直接暴露在公网。

不同智能体支持的续接、审批和附件功能有所不同。Mac 上的 DeepSeek Harness 需要安装[本地伴随组件](#deepseek-harness-on-mac)。处理交互审批时请保持手机应用在前台并已连接。操作桌面需要电脑解锁并授权。第三方模型可能单独收费。

[官网](https://niro.efremlee.com/) · [安装说明](https://niro.efremlee.com/download/) · [隐私政策](https://niro.efremlee.com/privacy/)

## Support

For installation and connection help, start with [the download page and FAQ](https://niro.efremlee.com/#faq-title) and the setup steps above. Keep the Mac and the chosen coding agents running, use the same LAN for pairing, and approve the phone on the Mac. DSH also needs its companion enabled · invalid OpenCode credentials must be corrected on the Mac. For remote access, check your own Tailscale/network reachability. For bug reports and questions, open an issue in this repository or read [SUPPORT.md](https://github.com/efrem-labs/niro-releases/blob/main/SUPPORT.md). Do not publish pairing tokens or provider credentials in support requests.

安装与连接问题请先查看[官网下载与常见问题](https://niro.efremlee.com/#faq-title)及上方设置步骤。首次配对时保持同一局域网、Mac 与代理运行，并在 Mac 上允许连接；DSH 还需伴随组件。请勿公开配对令牌或代理凭据。

## About this repository

This public repository contains **Niro Bridge release binaries and product documentation**. The Niro iPhone app is distributed through the App Store. The application source code is not published here.

Made by **EFREM Labs**.
