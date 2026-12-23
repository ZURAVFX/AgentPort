# AgentPort

Manage several Codex accounts, connect selected API providers and run supported local models from one desktop control centre.

[AgentPort for Codex on Zura](https://zuravfx.com/products/agentport/)

## Download AgentPort

**[Windows x64 installer 4.0.7](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.7/agentport-4.0.7-windows-x64.exe)**

**[Apple Silicon Mac preview 4.0.7](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.7/agentport-4.0.7-macos-arm64.dmg)** · [Mac ZIP alternative](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.7/agentport-4.0.7-macos-arm64.zip)

[Release notes](release-notes/v4.0.7.md) · [SHA-256 checksums](https://github.com/ZURAVFX/AgentPort/releases/download/v4.0.7/agentport-4.0.7-SHA256SUMS.txt)

**If Codex cannot start on Mac**, quit both apps, replace AgentPort in Applications and open AgentPort first. Wait for its window before reopening Codex.

To rename a saved account, open **Settings → Routing & integrations** and choose the pencil next to its name. If a sign-in was interrupted, choose **Forget** to clear the inactive entry. AgentPort keeps its files and checks for linked chats first.

## Using the new Control Centre

- **Overview** shows account allowances, reset times and provider balances. Switch the default account here. Existing chat overrides stay in place.
- **Cloud models** groups models by provider. Choose which models appear in Codex. Use **Max all** to raise reduced context windows or **Reset all** to restore context and compaction defaults for that provider.
- **Local models** on Windows lets you import selected models from Ollama, LM Studio, Bionic and Unsloth Studio. Choose **Add model** to review local files for Beelama, Basalt or Strata. The × beside a group lists all variants before removal. Your files stay on disk.
- **Settings** includes startup, appearance, routing, updates and repair.

Use the settings icon beside a model to change its context window and compaction point. Reopen Codex after changing the picker and start a new chat for new context limits.

## Checking for updates

AgentPort checks for new releases on launch and periodically while open. Choose **Settings → Updates & repair → Check for updates** to check manually. After verification, choose **Install update**. The installer waits for active work to finish. Versions 3.1.25 and later can discover the new installers automatically. If you use 3.1.24 or earlier, use the installer links above. Finish active work before installing.

## Accounts and providers

1. Open **Settings → Routing & integrations** and choose **Add account**. Give each sign-in a recognisable name.
2. Finish signing in through your browser. Repeat for each subscription.
3. Open **Overview** and choose **Switch** beside the account to use. The active turn keeps its original account. If you see HTTP 409 when using a saved account, switch to **Codex app login** and try a new turn.

The selected account needs access to the model. Cross-account acceptance of account-specific chat history and uploads is unverified.

Hover or focus a removable entry in Settings → Routing & integrations, Cloud models or Local models to reveal ×. Removing an account deletes its isolated login profile. Removing an imported model keeps the files on disk. The Custom community endpoint can be removed separately without disconnecting local runtimes. Reopen AgentPort after changing endpoint availability.

## Google sign-in

Sign in to the official Antigravity CLI. In **Cloud models → Antigravity**, choose **Load models** or refresh the list to read available Gemini and Claude models and their individual context limits. In Codex, look for the **(Antigravity)** label.

This preview supports text and Codex tools. Conversation text and tool results go to Antigravity and use your subscription allowance. Images and files are unsupported. Availability depends on your plan. Overview shows the allowances reported by the CLI.

Google Antigravity OAuth under Cloud models is a separate connection and requires your own Google desktop OAuth client. Use **Open browser** to reopen the setup page or **Cancel sign-in** to leave it.

## Local runtimes on Windows

Basalt setup builds the standard Qwen4 35B A3B NVIDIA pack for supported RTX 40 and 50 series cards with at least 16 GB of VRAM. Allow about 48 GB of downloads and 160 GiB of free space for the conversion. Setup enables startup at sign-in.

Strata offers Qwen4 Compact and Flash Next packs. Review the required memory, download size and destination before installing. Beelama handles supported GGUF files and Hugging Face links. Stop other models before starting a different runtime.

## Install or update

Finish active tasks and fully quit AgentPort and Codex. On Windows, run the installer over your existing copy. On Mac, open the DMG and replace AgentPort in Applications. Reopen AgentPort and Codex. The installer includes both the updated interface and matching router; no terminal build is required.

For external models, connect your provider in **Cloud models**, choose the models you want, and connect Codex in **Settings → Routing & integrations**. Fully quit and reopen Codex after changing its model list.

The **Mac build is an Apple Silicon preview**, ad hoc signed rather than Apple-notarised. macOS may block it; see the [Mac installation notes](release-notes/v3.1.22.md). It supports Codex and API providers; local inference is not included.

This repository distributes installers, checksums, release notes and the download page. Application source and development history are maintained privately.

[Report a compatibility issue](https://github.com/ZURAVFX/AgentPort/issues/new/choose).
