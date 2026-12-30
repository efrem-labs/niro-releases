# NIRO 0.5.0 · Meet nia, your personal AI assistant

[中文说明](#中文说明) · [Website](https://niro.efremlee.com/) · [App Store](https://apps.apple.com/app/niro/id6815434350?pt=129428589&ct=niro_github&mt=8) · [Download Bridge for Mac](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-478.dmg)

[![NIRO and nia — Pick up your AI chats on iPhone](assets/img/nia-050/share.jpg)](https://niro.efremlee.com/)

**NIRO 0.5.0 is now available on the App Store.** Meet Nia: ask about everyday tasks, switch between your configured AI models with continuity, and delegate work to supported desktop agents from your iPhone. Pair with the free Niro Bridge on macOS, Windows or Debian Linux. A running, reachable computer and a configured model or agent are required. Available actions vary by integration and permission.

Free connects one computer; eligible users can start a 7-day non-renewing Pro trial. Lifetime Pro is a one-time purchase. Third-party service fees are separate.

## One idea, two conversations

A radio picks up tomorrow’s news. Ask nia to write a missing person alert for your game. Then give it a twist. The person who’s missing is the one listening.

Two agents have a conversation called *Midnight Radio*. Pick the OpenCode thread, review the message and send it back to that conversation. Follow the task on your phone, open a notification to see the reply, or ask another agent for a second opinion. Open **Models & services** to see what answered.

| Write the opening | Choose the thread | Ask another agent | Check the model |
| :---: | :---: | :---: | :---: |
| ![Write the opening](assets/img/nia-050/en-0.png) | ![Choose the thread](assets/img/nia-050/en-1.png) | ![Ask another agent](assets/img/nia-050/en-2.png) | ![Check the model](assets/img/nia-050/en-3.png) |

## Niro Bridge for macOS, Windows and Linux

| System | Bridge 0.5.0 | Where to start |
| --- | --- | --- |
| Mac · Universal (Apple Silicon & Intel) · macOS 13+ | [Download DMG](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-478.dmg) · [SHA-256](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-478.txt) | Install the signed, Apple-notarized app and pair from the menu bar. |
| Windows · ARM64 / x64 | [ARM64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-478-win-arm64.zip) · [x64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-478-win-x64.zip) (unsigned ZIP) | Manage connections from the system tray and choose a window for desktop actions. |
| Linux · Debian arm64 / amd64 | [arm64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.478-1_arm64.deb) · [amd64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.478-1_amd64.deb) (DEB) | Hand off tasks and use browser actions. Desktop control depends on the display server. |

Build 478 · [SHA-256](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-478.txt) for all five installers. After automatic login on Linux, choose **Unlock login keyring** in NIRO when prompted.

The 0.5.0 release series can compare availability across people and places before you choose a time. For local inference, set up a compatible model service on the computer running Bridge. Windows and Linux do not need a separate Mac. Model weights and agent clients are installed separately.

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
| MiMo Desktop | Open existing conversations. Phone creation, cancellation and approvals are unavailable. |
| MiMo Code | Choose a local text model for nia. The model name shows which engine answers. Xiaomi’s metered API requires separate setup. |
| Codex | Use a signed-in account for answers. Resume a supported conversation in its authorized project. |
| Claude Code | Choose an available answer model. Project access for conversations is managed separately. |
| Gemini CLI | Choose the configured local model. Gemini app and web chat history stay separate. |
| Antigravity CLI | Choose an available Google Gemini model with your account. Model access and chat history are separate. |
| WorkBuddy Code (CodeBuddy) | Check available answer models in Bridge. The desktop app alone does not grant conversation access. |
| ZCode | Search authorized local conversation history where available. History access does not enable sending. |
| Codex Cloud | Cloud tasks require a compatible Codex version and a configured environment. |
| Gemini API · OpenAI API | Add your own key and set a budget. API usage may be billed separately from a subscription. |

Workspace browsing, file reading, attachments, model selection and session removal vary by provider. Agent API keys and model configuration remain on the computer.

### DeepSeek Harness on Mac

For DeepSeek Harness, Niro uses a small companion plugin in your Harness desktop profile. Install it by running the installer bundled inside Niro Bridge and then restarting DeepSeek Harness:

```bash
node "/Applications/Niro Bridge.app/Contents/Resources/harness-plugin/install.cjs"
```

The installer only adds or updates Niro's own entry in that profile, keeps a backup, and is safe to re-run. The companion talks to Niro Bridge over an owner-only Unix socket. Harness keeps its own approvals and sandbox. Other Harness profiles are not touched.

## 中文说明

**认识 nia，你的个人 AI 助理。** 离开电脑，也能在 iPhone 上找到刚才的对话，接着交代任务，查看进度和回复。以下功能需要 iPhone 版 NIRO 0.5.0 和电脑上已配置的模型或智能体。NIRO 0.5.0 已在 App Store 正式上线。可以在日常对话中处理事务，切换已配置的大脑并延续记忆，把复杂任务交给支持的桌面智能体。配合 macOS、Windows、Debian Linux 免费 Bridge 使用，电脑需保持运行且网络可达。各智能体功能与权限不同。

免费版可连接一台电脑；符合条件的用户可开启 7 天 Pro 免费试用（不会自动续费），永久 Pro 一次性买断。第三方服务费用另计。

### 用《午夜电台》试一次任务交接

电台收到了明天的新闻。请 nia 写一段寻人启事，再加一个反转——收音机前的听众，正是要找的人。

如果两个智能体都有名为《午夜电台》的对话，选中 OpenCode 的那一条，核对内容再发回原会话。收到通知后点开任务，就能接着看回复。想听听别的意见，可以从加号菜单邀请其他智能体。想知道谁回答了你，打开「模型与服务」就能查看来源。

| 先聊一个点子 | 选对原会话 | 邀请其他智能体 | 查看模型来源 |
| :---: | :---: | :---: | :---: |
| ![先聊一个点子](assets/img/nia-050/zh-Hans-0.png) | ![选对原会话](assets/img/nia-050/zh-Hans-1.png) | ![邀请其他智能体](assets/img/nia-050/zh-Hans-2.png) | ![查看模型来源](assets/img/nia-050/zh-Hans-3.png) |

### 三个平台上的 Niro Bridge

| 电脑系统 | 0.5.0 下载 | 使用方式 |
| --- | --- | --- |
| Mac · Apple 芯片 · macOS 13 及以上 | [下载 DMG](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-478.dmg) · [校验值](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-478.txt) | 安装包已签名并通过 Apple 公证，从菜单栏配对。 |
| Windows · ARM64 / x64 | [ARM64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-478-win-arm64.zip) · [x64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/Niro-Bridge-0.5.0-478-win-x64.zip)（未签名 ZIP） | 在系统托盘管理连接，指定允许操作的窗口。 |
| Linux · Debian arm64 / amd64 | [arm64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.478-1_arm64.deb) · [amd64](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/niro-bridge_0.5.0.rc.478-1_amd64.deb)（DEB） | 支持任务交接和浏览器操作，桌面控制取决于显示服务。 |

构建 478 · 五个安装包共用一份[SHA-256](https://github.com/efrem-labs/niro-releases/releases/download/v0.5.0/SHA256SUMS-0.5.0-478.txt) 校验清单。Linux 自动登录后如提示密钥环锁定，请在 NIRO 里点「解锁登录密钥环」。

首次配对时让手机和电脑连入同一局域网，在电脑上允许连接。外出时让电脑保持唤醒，运行 Bridge，通过 Tailscale 等私有网络连接。请勿把 Bridge 端口直接暴露在公网。

0.5.0 系列可以根据你提供的时段核对人员和场地的空档。Windows 和 Linux 可使用各自电脑上的模型服务，无需另一台 Mac。请另行安装模型和智能体客户端。

### 智能体与服务

在电脑上连接模型后，在手机的「模型与服务 → 智能体」选择回答来源。

| 智能体或服务 | 可用范围 |
| --- | --- |
| MiMo Desktop | 可查看已有会话，暂不支持在手机上新建、取消或审批。 |
| MiMo Code | 连接本地文字模型后，可选 MiMo Code 为 nia 回答。实际模型名会一起显示。小米 API 需另配，按量计费。 |
| Codex | 登录后可用于回答。项目授权后，可接续支持的原会话。 |
| Claude Code | 可用模型可为 nia 回答，项目会话权限单独管理。 |
| Gemini CLI | 使用已配置的本地模型，不导入 Gemini 网页和应用的聊天。 |
| Antigravity CLI | 使用已登录账号可选的 Google Gemini 模型。可回答不代表可以读取历史。 |
| WorkBuddy Code (CodeBuddy) | 在 Bridge 查看可用于回答的模型。安装桌面应用不会自动授权会话。 |
| ZCode | 可在支持的环境中检索已授权的本地历史，读取权限不包含代发消息。 |
| Codex Cloud | 云任务需要兼容的 Codex 版本及已配置的云环境。 |
| Gemini API · OpenAI API | 使用自己的密钥并设置预算。API 费用可能与订阅分开计算。 |

不同智能体支持的续接、审批和附件功能有所不同。Mac 上的 DeepSeek Harness 需要安装[本地伴随组件](#deepseek-harness-on-mac)。处理交互审批时请保持手机应用在前台并已连接。操作桌面需要电脑解锁并授权。第三方模型可能单独收费。

[官网](https://niro.efremlee.com/) · [安装说明](https://niro.efremlee.com/download/) · [隐私政策](https://niro.efremlee.com/privacy/)

## Support

For installation and connection help, start with [the download page and FAQ](https://niro.efremlee.com/#faq-title) and the setup steps above. Keep the paired computer and the chosen coding agents running, use the same LAN for pairing, and approve the phone on the computer. DSH on Mac also needs its companion enabled; invalid OpenCode credentials must be corrected on the host computer. For remote access, check your own Tailscale/network reachability. For bug reports and questions, open an issue in this repository or read [SUPPORT.md](https://github.com/efrem-labs/niro-releases/blob/main/SUPPORT.md). Do not publish pairing tokens or provider credentials in support requests.

安装与连接问题请先查看[官网下载与常见问题](https://niro.efremlee.com/#faq-title)及上方设置步骤。首次配对时保持同一局域网、电脑与智能体运行，并在电脑上允许连接；Mac 上的 DSH 还需伴随组件。请勿公开配对令牌或代理凭据。

## About this repository

This public repository contains **Niro Bridge release binaries and product documentation**. The Niro iPhone app is distributed through the App Store. The application source code is not published here.

Made by **EFREM Labs**.
