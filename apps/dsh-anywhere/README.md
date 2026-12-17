# DSH Anywhere

The mobile app for DeepSeek Harness. Your agents run on your Mac or Windows computer, and you work with them from your iPhone or Android phone.

Tell **Dodo** to migrate billing to v2, fix a flaky checkout spec, and benchmark API p99 latency in parallel. Dodo starts and watches the worker sessions on your computer, surfaces questions right inside the thread, and links directly to each session. Tap **Run it** to answer, or open any worker session to inspect syntax-highlighted diffs, inline charts presented by the agent, live context occupancy, and background jobs.

## Dodo: coordinate parallel work from your phone

- **Pinned Dodo entry** above your chats shows at a glance how many sessions Dodo is watching and how many are waiting for you.
- **Multi-conversation delegation**: start multiple Dodo conversations, switch between them, route follow-ups back into an existing worker chat, or let Dodo start a fresh chat on a specific model.
- **Tappable session links and Watching view**: tap any session name in Dodo's reply to jump straight into that worker chat, or open Watching to inspect or unwatch active sessions. Approvals always stay with you.
- **Editable instructions and shared memory**: read and update Dodo's instructions (`AGENTS.md`) and shared memory (`MEMORY.md`) directly from your phone with one-step undo, or ask Dodo to remember lasting preferences.

## Pairing and privacy

DSH Anywhere pairs with DSH Desktop on macOS (Apple silicon or Intel) or Windows x64 by scanning a one-time code from Settings → DSH Anywhere → Pair a phone, verified with four matching emoji.

Your agents, API keys and subscriptions stay on your computer. The phone connects over an end-to-end encrypted tunnel—direct on local Wi-Fi, peer-to-peer or via a relay—with no account to create and no server of your own to run. A built-in sample mode also lets you explore the app with no computer linked.

## Follow your agents

- See every chat grouped by workspace with each chat's model shown inline, chats waiting for you surfaced at the top, and a two-column sidebar layout on tablets and wide screens.
- Read replies as they stream, with thinking, tool calls and intermediate notes folded into a single collapsible row that stays pinned while expanded.
- Inspect charts, screenshots and files the agent presents right inside the conversation, with full-screen zoom, save and share.
- Open a running chat's activity card to inspect context occupancy, active goal, to-dos, subagent sessions and background jobs.
- Watch any background job's live output and stop that job individually.
- Get notified when an agent finishes, stops on an error, or needs your answer.

## Decide, speak and manage from the phone

- Answer agent questions by picking an option or typing your own reply, approve or reject commands, or stop a run.
- Dictate messages with voice input right beside Send, attach photos or files, and switch models.
- Start, rename, fork, pin and archive chats, inspect files, terminals and trajectories, and review automation schedules.
- Manage DSH Desktop settings, plugin updates (single, all, or automatic while idle), speech models, providers, capabilities and workspace options right from the phone.

## Design and languages

True-black dark mode and neutral light mode with Geist typography, available in Simplified Chinese, Traditional Chinese, English, Spanish, French, Korean, Japanese and Russian.

## Links

- [Website](https://dsh-anywhere.jingtao.io)
- [Source code](https://github.com/jt-wang/dsh-anywhere)

MIT licensed. Built on Pavel Logachev's DSH Mobile and Tailscale's Tailcat. An unofficial app for DeepSeek Harness, not affiliated with DeepSeek.
