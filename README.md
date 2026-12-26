<p align="center"><img src="logo.png" width="128" alt="AgentAwake"></p>

# AgentAwake

**Keep a MacBook running with the lid closed while Claude Code, Codex or another AI agent works, then let it sleep.**

AgentAwake is a macOS menu bar app by [SyncEdge](https://syncedge.tech). It works on battery and on power, with no external
display. [Website](https://syncedge.tech/en/agentawake/) · [Download](https://github.com/SyncEdge/agentawake-releases/releases/latest) · 14-day free trial, no card

```sh
brew install --cask syncedge/tap/agentawake
```

## Why closing the lid stops your agent

Claude Code runs `caffeinate` while it replies. That stops idle sleep, but not the sleep that closing the lid causes.
`sudo pmset -a disablesleep 1` does stop it, but it stays on until you undo it: on battery the Mac can run until it is empty.

AgentAwake makes that switch for you, only while an agent is working, and undoes it after a short grace period.

## What it does

- **Knows when an agent is working.** Hooks for Codex and opencode, the `caffeinate` Claude Code runs while it replies, and
  processor activity for Gemini CLI, aider and any other command you add.
- **Battery floor.** On battery, the Mac may sleep at 10, 15, 20 or 25%, your choice.
- **Heat.** Pauses when macOS reports serious heat, and runs the fans harder while the lid is closed.
- **Checks itself.** Shows "Lid sleep blocked ✓" only after reading the setting back from macOS.
- **Cleans up.** A watchdog turns lid sleep back on within 60 seconds if the app stops.
- **Narrow permission.** Its sudo rule allows exactly three `pmset` commands.

## Do you need it?

- Lid open: no. `caffeinate -i <command>` is enough.
- One long job now and then: the two `pmset` commands are free, and
  [this guide](https://syncedge.tech/en/guides/keep-claude-code-running-lid-closed/) has a script that undoes them for you.
- You often close the lid and walk away: that is what AgentAwake is for.
- Still choosing: [AgentAwake compared with caffeinate, pmset, Amphetamine and Hold My Lid](https://syncedge.tech/en/guides/agentawake-vs-amphetamine-hold-my-lid/).

## Price and requirements

Everything works for 14 days without a card or an account. After that it is $9.99 a year or $19.99 once, for up to 3 Macs, bought inside the app.
MacBook with macOS 14 or later, Apple silicon or Intel. The app is closed source; the Claude Code plugin in this repository is MIT.

## Install

1. Download `AgentAwake-<version>.dmg` from the [newest release](https://github.com/SyncEdge/agentawake-releases/releases/latest), or use Homebrew as above.
2. Open it and double-click **AgentAwake**. It moves itself to Applications. (Homebrew: just open AgentAwake.)
3. In the Welcome window, click **Set up** and enter your Mac password once.

AgentAwake checks for updates once a day and asks before installing, so `brew upgrade` skips it.
To remove it, first choose **Uninstall helper…** in the AgentAwake panel (it removes the parts Set up added
outside the app), then delete the app or run `brew uninstall --cask agentawake`. Tap: [SyncEdge/homebrew-tap](https://github.com/SyncEdge/homebrew-tap).

## Claude Code plugin

The plugin tells Claude, at the start of each session, to start long background jobs, `/loop` waits and background
agents so AgentAwake keeps the Mac awake until they finish. It needs the app installed; without it the plugin does nothing.
In Claude Code:

```
/plugin marketplace add SyncEdge/agentawake-releases
/plugin install agentawake@syncedge
```

Or in a terminal:

```sh
claude plugin marketplace add SyncEdge/agentawake-releases
claude plugin install agentawake@syncedge
```

Plugin files: [`claude-code/agentawake`](claude-code/agentawake). The app's **Connect agents…** window adds the same hook
without the plugin.

## Help

**Report a problem…** in the AgentAwake menu, [open an issue](https://github.com/SyncEdge/agentawake-releases/issues), or write to support@syncedge.tech.

**0.9.x versions were time-limited betas.** Install the newest release instead.
