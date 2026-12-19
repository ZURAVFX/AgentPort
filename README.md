# AgentPort

Manage several Codex accounts, connect selected API providers and run supported local models from one desktop control centre.

[AgentPort for Codex on Zura](https://zuravfx.com/products/agentport/)

## Download AgentPort

**[Windows x64 installer 4.0.1](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.1/agentport-4.0.1-windows-x64.exe)**

**[Apple Silicon Mac preview 4.0.1](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.1/agentport-4.0.1-macos-arm64.dmg)** · [Mac ZIP alternative](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.1/agentport-4.0.1-macos-arm64.zip)

[Release notes](release-notes/v4.0.1.md) · [SHA-256 checksums](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.1/agentport-4.0.1-SHA256SUMS.txt)

To rename a saved account, open **Settings → Routing & integrations** and choose the pencil next to its name. If a sign-in was interrupted, choose **Forget** to clear the inactive entry. AgentPort keeps its files and checks for linked chats first.

## Using the new Control Centre

- **Overview** shows the latest measured output speed, Codex account allowances, reported plan credits, reset countdowns and provider balances. Hover over a countdown for the reset time in your time zone. If you have the Antigravity CLI, Overview also shows reported weekly and five-hour limits and reset times by model group. Switch changes the default for subsequent turns. Per-chat overrides stay in place.
- **API models** searches across connected providers. Switch on the routes you want to see in Codex, then fully quit and reopen Codex.
- **Local models** on Windows groups variants by family. Choose **Add model** for Beelama GGUF imports, Basalt setup or Strata packs. Basalt distinguishes NVIDIA standard from an installed Unbound v1.4 pack. Its two checkpoints share one server and load on demand.
- **Context** adjusts the window for each supported GPT model. Select a preset, or expand a model for precise limits and the reset option. Reopen Codex and start a new chat after saving.
- **Settings** includes startup, appearance, routing, updates and repair. For the previous interface choose **Appearance → Use classic layout**. Switch back from Appearance in Classic.

## Checking for updates

AgentPort checks for new releases on launch and periodically while open. Choose **Settings → Updates & repair → Check for updates** to check manually. After verification, choose **Install update**. The installer waits for active work to finish. Versions 3.1.25 and later can discover the new installers automatically. If you use 3.1.24 or earlier, use the installer links above. Finish active work before installing.

## Accounts and providers

1. Open **Settings → Routing & integrations** and choose **Add account**. Give each sign-in a recognisable name.
2. Finish signing in through your browser. Repeat for each subscription.
3. Open **Overview** and choose **Switch** beside the account to use. The active turn keeps its original account. If you see HTTP 409 when using a saved account, switch to **Codex app login** and try a new turn.

Classic retains Context Manager for per-chat routing, Add Codex account and recovering interrupted sign-ins. The selected account needs access to the model. Cross-account acceptance of account-specific chat history and uploads is unverified.

In Classic, **Harness → Ask Gemini** lets you enable delegated requests with the Antigravity CLI. Review access before sharing tools with Gemini. If Codex disables Send at your allowance limit, finish pending work and quit Codex before changing **Settings → Codex routing → External models only** in Classic. Provider fees and limits apply.

Hover or focus a removable entry in Settings → Routing & integrations, API models or Local models to reveal ×. Removing an account deletes its isolated login profile. Removing an imported model keeps the files on disk. The Custom community endpoint can be removed separately without disconnecting local runtimes. Reopen AgentPort after changing endpoint availability.

## Google sign-in

The Antigravity CLI supplies the limits shown in Overview. Google Antigravity OAuth under API models is a separate connection and requires your own Google desktop OAuth client. Use **Open browser** to reopen the setup page or **Cancel sign-in** to leave it.

## Local runtimes on Windows

Basalt setup builds the standard Qwen4 35B A3B NVIDIA pack for supported RTX 40 and 50 series cards with at least 16 GB of VRAM. Allow about 48 GB of downloads and 160 GiB of free space for the conversion. Setup enables startup at sign-in.

Strata offers Qwen4 Compact and Flash Next packs. Review the required memory, download size and destination before installing. Beelama handles supported GGUF files and Hugging Face links. Stop other models before starting a different runtime.

## Install or update

Finish active tasks and fully quit AgentPort and Codex. On Windows, run the installer over your existing copy. On Mac, open the DMG and replace AgentPort in Applications. Reopen AgentPort and Codex. The installer includes both the updated interface and matching router; no terminal build is required.

For external models, connect your provider in **API Models**, choose the models you want, and connect Codex in **Settings → Routing & integrations**. Fully quit and reopen Codex after changing its model list.

The **Mac build is an Apple Silicon preview**, ad hoc signed rather than Apple-notarised. macOS may block it; see the [Mac installation notes](release-notes/v3.1.22.md). It supports Codex and API providers; local inference is not included.

This repository distributes installers, checksums, release notes and the download page. Application source and development history are maintained privately.

[Report a compatibility issue](https://github.com/ZURAVFX/AgentPort/issues/new/choose).
