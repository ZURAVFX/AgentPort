# AgentPort

Manage several Codex accounts, connect selected API providers and run supported local models from one desktop control centre.

[AgentPort for Codex on Zura](https://zuravfx.com/products/agentport/)

## Download AgentPort

**[Windows x64 installer 3.1.53](https://github.com/ZURAVFX/AgentPort/releases/download/v3.1.53/agentport-3.1.53-windows-x64.exe)**

**[Apple Silicon Mac preview 3.1.53](https://github.com/ZURAVFX/AgentPort/releases/download/v3.1.53/agentport-3.1.53-macos-arm64.dmg)** · [Mac ZIP alternative](https://github.com/ZURAVFX/AgentPort/releases/download/v3.1.53/agentport-3.1.53-macos-arm64.zip)

[Release notes](release-notes/v3.1.53.md) · [SHA-256 checksums](https://github.com/ZURAVFX/AgentPort/releases/download/v3.1.53/agentport-3.1.53-SHA256SUMS.txt)

Windows and Apple Silicon downloads both contain AgentPort 3.1.53.

## Checking for updates

Open **Settings → Check for updates** to see your installed version, check for a new release or retry a failed download. Refresh also checks for updates. When a verified installer is ready, choose **Install update**. If your version has no check button, use the download links above.

## Saved accounts and sign-in

Version 3.1.52 fixed a sign-in issue where a refresh on one account could prevent the browser opening for another. It also checks for completed sign-ins that left chats reporting HTTP 409.

If chats are blocked, choose **Context Manager → Global Codex routing account → Codex app login (default)** and send a new message. You can switch back once the saved account shows **Ready**. Existing per-chat overrides are preserved.

If an interrupted sign-in leaves a row locked, restart Windows and refresh AgentPort. To discard only an inactive interrupted entry, choose **Forget stuck entry**. This keeps the original profile files. If the same account is already listed, sign in on its existing row.

## When Codex disables Send

Installing the update keeps your existing routing choice. Finish active tasks and quit Codex. Open **Settings → Codex routing → External models only** in AgentPort. Choose a connected model, reopen Codex and start a new chat. To restore GPT and your previous model, quit Codex and switch the option off. Your ChatGPT sign-in is saved. Your chosen provider’s rates and limits apply. Desktop behaviour varies by Codex version.

## Ask Gemini in Codex

Open **Harness → Ask Gemini** to sign in with Google through the official Antigravity CLI and enable Ask Gemini in Codex. In a chat, list the Gemini models available to your account and name the one you want to use for the delegated task.

For direct tool access, approve individual local stdio MCP servers under **Codex MCP tool access**, then name the approved servers in your request. Tool results may be sent to Gemini. Codex can also pass selected results from its other MCP tools as text context.

## Qwen4 with Basalt on Windows

Go to **Local → Qwen4 35B A3B · NVIDIA NVFP4 → Set up**. AgentPort installs the matching runtime for supported RTX 40 and 50 series cards with at least 16 GB of VRAM. Review the storage requirements before choosing **Install and enable**. The optional model download is about 48 GB and the local build needs 160 GiB free. The finished pack uses about 42 GiB.

Choose Basalt in the Codex picker for local text generation with a 128K context window. The model loads on the first request and unloads after ten idle minutes. **Disable** removes the picker entry and startup shortcut while keeping the weights.

## Qwen4 Compact with Strata

On supported Windows NVIDIA PCs, **Local → Qwen4 Compact · Strata** preselects Qwen4 Compact at 32K context. Review the approximately 23.4 GB download before installing. AgentPort adds the model to Codex when it is running. Flash Next remains available and existing setups retain their saved selection.

## Automatic GPT model discovery

AgentPort refreshes native GPT models from your signed-in account at service start and every five minutes. An older CLI no longer freezes discovery, and a missing Codex cache no longer hides successfully discovered models. New model names do not require an AgentPort release or a manual catalogue update. Account access and Codex compatibility still apply.

If GPT-6.2-Sol or GPT-6.2-Astra is already in the catalogue but missing from the Codex picker, fully quit and reopen Codex, then start a new chat. A running Codex app can retain the model list it loaded at launch.

## Clearer local controls and interface

3.1.43 fixes the cramped Dashboard speed table and page overflow. Model names and every speed metric stay visible at desktop and narrow window sizes. It also includes the shared light and dark visual design, larger controls, clearer states and simpler model rows. Local includes the tested native NInfer GSQ3 profile and Flash Next with Strata, with explicit Start and Stop & unload controls. Existing native GSQ3 files in WSL are reused; a fresh system still needs the native runtime and model installed as shown in Setup. No real model was reloaded during this interface audit.

## GPT context windows

In **Context Manager → GPT context windows**, configure each native GPT model independently. Choose **Max** to use the supported window with compaction at 90% of its usable space. For GPT-6.2 Astra and Sol, that gives an 872,000-token window with compaction at 745,560 tokens. Codex default, custom limits and the 1M preset on compatible models are also available. Save, fully quit and reopen Codex, then start a new chat. Larger budgets can increase latency and usage. Local and third-party models retain their own settings.

Account sign-in now keeps device codes visible, with copy, retry and cancel controls. NVIDIA NIM request compatibility fixes are included.

## Optional routing settings

**Alternative Codex routing (advanced)** is a compatibility mode, not the main AgentPort switch. Standard routing can work with it off. Leave it unchanged when models are working. **Allow ChatGPT in other local apps** is only needed to let other local clients spend your ChatGPT allowance; Codex itself and saved-account switching do not need it.

## Global routing and startup

The top of Context Manager now holds **Global Codex routing account**. It selects the subscription for chats following the global default; per-chat choices stay in place. Settings and Usage link to this one set of account controls.

**Settings → Background service → Run at startup** opens AgentPort when you sign in to your computer. This manages the app login entry separately from the router service start policy. It stays unchanged until you choose a setting.

## Steering and updates

3.1.43 fixes AgentPort rejecting Codex interruption messages while steering a running reply. Install update now queues the verified installer while model requests, downloads or sign-in are active, with a clear waiting message and Cancel update. It opens when the router is confirmed idle. Finish active chats before installation, then reopen AgentPort and Codex to load the updated router. On Mac, finish the usual Applications replacement after the DMG opens. Windows and Apple Silicon packages share the same tested source.

Older versions retain their old busy-update behaviour until updated once. Finish active requests before that first installation. Queue state lasts for the current AgentPort session.

## Find your models

Routed model names in Codex start with their provider, for example `(OpenRouter) Qwen`. API Models groups providers alphabetically, with free models first and model names A–Z. Certified subagent routes retain their priority slots in Codex. NVIDIA NIM setup is under **API Models → Connect provider → NVIDIA NIM**.

## Usage and account allowances

Usage shows each saved Codex subscription separately, including its reported allowance windows and reset times. Account management is at the top of Context Manager. Usage retains allowance readings and performance details.

## Claude Haiku removed

Claude Haiku is removed from the catalogue. Stale Haiku requests are blocked locally before forwarding. Its usage behaviour was not reliable enough to keep available. Native GPT context settings stay at their defaults unless you save a per-model override.

## Subscription switching and updates

Choose **Use this subscription** at the top of Context Manager. Browser sign-in keeps each saved account separate and reports whether login completed. Newer releases download automatically on launch, with size and checksum verification and an **Install update** button. OpenCode model discovery refreshes on every launch, preserving your choices.

## Add your Codex subscriptions

1. Open **Context Manager** and click **Add Codex account** in the top card.
2. Finish sign-in in your browser. Repeat for each ChatGPT subscription you use.
3. Choose **Use this subscription**. The next message uses that account, without restarting Codex. To override a particular chat, select its account in the session list below and press Apply.

You do not need a separate account-manager app or multiple Codex windows. A running task keeps its account; a pending change applies at a confirmed new turn. Existing conversation IDs and Open app/Resume controls are retained. The selected account must support the model, and live cross-account acceptance of account-scoped context remains unverified.

## Install or update

Finish active tasks and fully quit AgentPort and Codex. On Windows, run the installer over your existing copy. On Mac, open the DMG and replace AgentPort in Applications. Reopen AgentPort and Codex. The installer includes both the updated interface and matching router; no terminal build is required.

For external models, connect your provider in **API Models**, choose the models you want, and enable Codex in **Harness**. Fully quit and reopen Codex after changing its model list.

The **Mac build is an Apple Silicon preview**, ad hoc signed rather than Apple-notarised. macOS may block it; see the [Mac installation notes](release-notes/v3.1.22.md). It supports Codex and API providers; local inference is not included.

This repository distributes installers, checksums, release notes and the download page. Application source and development history are maintained privately.

[Report a compatibility issue](https://github.com/ZURAVFX/AgentPort/issues/new/choose).
