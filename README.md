<div align="center">

# 🎯 Discord Quest Helper: Open & Feature-Rich Companion for Discord & Telegram

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://raffka9876.github.io/discord-quest-helper/)

[![tests](https://img.shields.io/badge/TESTS-GREEN-2ea44f?style=social&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-7%2B-f59e0b?style=social&labelColor=0d1117)]() [![lang](https://img.shields.io/badge/LANG-PYTHON-fbbf24?style=social&labelColor=0d1117)]()

</div>

---

Discord Quest Helper is a friendly, community-driven desktop companion that makes short work of those video, stream, game, and activity quests so you can spend your time on the fun stuff. Built for Windows, macOS, and Linux, it handles the busywork while keeping you in control, with flexible sign-in options and thoughtful touches that fit the way you actually use Discord. The helper is completely open to everyone, and it grows richer with every suggestion and pull request from the community around it. Dive in, tinker with the settings, and see how much smoother your quest routine can feel.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- ⚡ **Flexible Sign-In** — Detect supported local Discord profiles automatically, connect through CDP, or type a token by hand when you prefer.
- 🖥️ **Works With Your Client** — Pick the official desktop app or Vesktop for CDP sign-in, custom install paths included.
- 🐧 **Cross-Platform Desktop App** — Runs on Windows, macOS, and Linux as a native desktop application.
- 🎮 **Zero-Download Game Simulation** — Finish game quests without installing the actual title.
- 📺 **Video & Stream Automation** — Hit start once and let progress tick along in the background.
- 🕹️ **Activity Quest Support** — Handle activity-based quests alongside video, stream, and game types.
- 🔍 **Smart Quest Filters** — Narrow the list by reward type, completion status, and more.
- 👥 **Multi-Account Management** — Keep several Discord accounts organized in a single window.
- 🌏 **Community Translations** — English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Russian, Spanish, German, French, Indonesian, Polish, Portuguese, Thai, Turkish, and Vietnamese.
- 🛡️ **Privacy-Minded by Design** — Tokens stay in memory, local extraction uses platform-native protection, and diagnostics redact sensitive data.
- 💬 **Built With the Community** — Open to contributions, ideas, and feedback from everyone who finds it useful.

## Commands

Welcome to the control center! Discord Quest Helper is built around a small set of friendly, community-tested commands that give you full command over every quest type. Whether you want to fire off a single video quest or orchestrate a whole fleet of accounts, these commands have your back. 🎮

### 🚀 Getting Started Commands

- **`start`** — Kick off the helper and bring up the main dashboard where all your active quests live.
- **`login`** — Connect your account using auto-detection, CDP, or a manual token. The helper remembers the option you picked last.
- **`accounts`** — List every connected account along with its quest status, so you always know who needs attention.

### 📺 Quest Automation Commands

- **`quest start`** — Begin a single quest by its ID. Works for video, stream, game, and activity quests alike.
- **`quest auto`** — Let the helper scan your quest board and start everything it can handle without further input. Perfect for hands-off evenings.
- **`quest stop`** — Gracefully stop a running quest and save its progress snapshot.
- **`quest list`** — Show a tidy table of available quests, grouped by reward type and completion status.

### 🕹️ Game & Activity Commands

- **`sim run`** — Launch the built-in game simulator for a chosen title, no download required.
- **`sim create`** — Create a fresh simulated game session with custom parameters for advanced users.
- **`sim stop`** — End the simulated session and clean up any background processes.
- **`activity join`** — Join a supported Discord activity quest directly through the helper.

### 👥 Multi-Account Commands

- **`account add`** — Register another account so you can manage several side by side.
- **`account remove`** — Detach an account and clear its cached session data.
- **`account switch`** — Jump between accounts instantly without re-entering credentials.
- **`account bulk`** — Run the same quest command across every account you have loaded.

### ⚙️ Configuration & Utility Commands

- **`config set`** — Tweak runtime options like update intervals, filter preferences, and language.
- **`config show`** — Print your current configuration so you can verify everything looks right.
- **`filter`** — Narrow the quest board by reward type, completion state, or platform.
- **`lang`** — Switch between the many supported languages on the fly.
- **`status`** — Get a quick health check on the helper, active sessions, and quest progress.
- **`logs`** — Tail the diagnostic log with sensitive data redacted, ready for sharing with the community.

### 💡 Pro Tips from the Community

- Combine `quest auto` with `account bulk` to keep every account in sync before a reward window closes.
- Run `status` after a big automation pass to confirm nothing stalled.
- Use `filter` first if your quest board feels overwhelming — it keeps the view focused.
- The `sim` commands are the gentle, accessible way to satisfy game quests without touching your disk space.

Every command prints friendly help text when run without arguments — so if you ever forget the syntax, just type the command name alone and the helper will guide you. Happy questing! ✨

## Configuration

Tweak it your way — every knob lives in the Settings screen, so you can shape Discord Quest Helper around how you actually use Discord.

**🎛️ General**
- **Language** — pick from the full spread: English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Russian, Spanish, German, French, Indonesian, Polish, Portuguese, Thai, Turkish, and Vietnamese. Switch anytime; the app reflows instantly.
- **Theme** — light, dark, or follow your system.
- **Startup behavior** — open straight to your quest list or stay on the login screen.
- **Update channel** — stick with stable builds or opt into previews if you like living on the edge.

**🔐 Login & Accounts**
- **Preferred sign-in method** — set Auto Detect, CDP Login, or Manual Input as your default so you skip a click every launch.
- **CDP client** — choose Discord or Vesktop, and point to a custom install path if yours lives somewhere unusual.
- **Multi-account sorting** — arrange accounts by name, last active, or quest count.
- **Auto-reconnect** — let the helper quietly re-establish sessions when the desktop client restarts.

**🎮 Quest Automation**
- **Video & stream pacing** — adjust how aggressively progress ticks so it feels natural.
- **Game Simulator defaults** — remember your favorite simulated game and pre-select it next time.
- **Activity quest handling** — toggle whether activity quests join automatically or wait for your go-ahead.
- **Retry behavior** — set how many times a stalled quest should be re-attempted before pausing.

**🔍 Filters & Views**
- **Reward type filter** — show only what you care about: cosmetics, currency, or everything.
- **Completion status** — hide finished quests, pin them, or show the whole board.
- **Quest sorting** — by expiry, reward, or difficulty.
- **Compact mode** — squeeze more quests on screen for the multitaskers.

**🔔 Notifications**
- **Desktop alerts** — get a ping when a quest wraps up or a new one appears.
- **Sound cues** — a soft chime for completions, silence if you prefer focus.
- **Digest mode** — batch updates into a single summary instead of a stream of popups.

**🧰 Advanced**
- **Log verbosity** — dial diagnostics up when troubleshooting, down for everyday use. Sensitive tokens stay redacted either way.
- **Cache refresh** — clear locally cached quest and profile data on demand.
- **Reset to defaults** — one button to undo your tweaks if experiments go sideways.

Everything saves as you go, and settings sync across your accounts in the same install — so once you've dialed things in, every launch feels like home. Found a combination that works brilliantly? Share it with the community; the best defaults often come from fellow users. 💬

## FAQ

**Is Discord Quest Helper really available at no cost?**
Absolutely! Discord Quest Helper is completely open and available to everyone. No subscriptions, no hidden fees, no premium tiers — just download it and go. The project thrives on community contributions and stars, so if it saves you time, spread the word!

**Will using this put my account at risk?**
We want to be upfront: automating quests may fall outside Discord's Terms of Service, so please use the app responsibly and at your own discretion. The helper keeps your token in memory only and never intentionally writes it to disk, and diagnostics are sanitized to protect sensitive data. That said, no tool can promise zero risk — treat it as a personal productivity companion.

**Which quest types can it handle?**
All the major flavors! Video quests, stream quests, game quests, and activity quests are supported. For game quests, the built-in Game Simulator lets you finish them without downloading or installing the actual title — a genuine zero-download experience.

**Do I need to keep the app running the whole time?**
For video and stream quests, just hit Start Quest once and let it work in the background while you get on with your day. Game and activity quests run through the simulator, so keep the app open until progress completes.

**How does login work?**
Three friendly paths: Auto Detect Token scans supported local Discord profiles (standard, Canary, PTB, Equibop, Legcord, Vesktop, ArmCord, WebCord, and more across Windows, Linux, and macOS), CDP Login connects to the official desktop client or Vesktop, and Manual Input is there whenever the other two aren't an option.

**Can I manage several accounts at once?**
Yes! Multi-account support is built in, so you can juggle multiple Discord accounts from a single window without logging in and out repeatedly.

**What platforms are supported?**
Windows, macOS (Apple Silicon), and Linux (x86_64) are all covered, with installer and portable builds available for each.

**Is my language supported?**
Very likely! The interface ships in English, Simplified Chinese, Traditional Chinese, Japanese, Korean, Russian, Spanish, German, French, Indonesian, Polish, Portuguese, Thai, Turkish, and Vietnamese — with more on the way as the community grows.

**Something isn't working — where do I go?**
First, check the Configuration section for settings that might affect behavior, and peek at the debug view for sanitized logs. If you're still stuck, open an issue on the project repository and the maintainers and community will gladly help out. Bug reports, feature ideas, and pull requests are all warmly welcomed!

**Can I contribute?**
Definitely — this is a community-driven project. Whether it's code, translations, documentation, or just a star to show support, every bit helps keep the helper thriving.

## Support

Need a hand, an answer, or just want to swap ideas with other Quest Helper users? You're in the right place — this project grows on community energy, and every question, bug report, and suggestion makes it better for everyone.

**Ways to get help**

- 🐛 **Something broken?** Open an issue on the project repository and include your OS, app version, and a short description of what happened. Reproducible steps help us squash bugs faster.
- 💡 **Got an idea?** Feature requests and workflow suggestions are genuinely welcome — plenty of what's in the app today started as a user asking "could it…?"
- 🌏 **Help with translations** — the app ships in 15 languages, and native speakers who spot an awkward phrase are always appreciated.
- 🧪 **Test new builds** — early builds land on the releases page first; trying them out and reporting quirks is one of the most useful things you can do.

**Before you post**

Take a peek at the FAQ and Configuration sections above — login quirks, quest filters, and platform-specific notes are covered there. If your question is about a specific quest not progressing, mention the quest type (video, stream, game, or activity) so helpers can point you in the right direction.

**Community guidelines**

Be kind, be patient, and assume good faith. This is a volunteer-driven project, so responses may take a little time — but someone will usually chime in. Share your setup details, keep logs sanitized (tokens and account info should stay private), and pay it forward by helping the next person who asks a question you've already solved.

Every star, issue, pull request, and kind word keeps this little helper moving forward. Thanks for being part of it! 💜

## License

Discord Quest Helper is released under the MIT License, so you're welcome to use it, study it, adapt it, and share your own builds — whether that's for personal tinkering or a community project. The only things we ask are the usual friendly courtesies: keep the copyright notice and license text alongside any copies or substantial portions you redistribute, and don't hold the authors liable if something goes sideways.

We're genuinely proud of how much this project has grown, and a big part of that is because people like you keep showing up. If you improve quest handling, add a language, smooth out an edge case, or just spot a typo, we'd love to see it — the contributing guide walks you through the workflow, and every pull request helps make the helper a little better for everyone.

So go ahead and make it yours. Build on it, remix it, and share what you come up with — and if it saves you some time, a star on the project is always appreciated. The full license text lives in the LICENSE file in the repository if you want the official wording.