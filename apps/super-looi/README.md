# Super-LOOI

Super-LOOI turns an iOS or Android phone into an expressive desk companion and personal AI agent, built with Native Shell (NSH), TSX, and Rust. It stays dark and calm on your desk with animated eyes, wakes to "Hey LOOI," and opens into a full management workspace for tasks, live voice, Linux execution, smart home devices, Bluetooth hardware control, and optional plugins.

![Super-LOOI companion screen showing animated eyes and a live thinking task pill](preview0.png)

## Expressive desk companion and live tasks

The companion screen presents 72 declarative expressions across idle, listening, thinking, speaking, emotion, and dock interaction states. Blinks, gaze, and subtle motion respond to what the agent is doing, while a compact status pill tracks active runs right on the face view.

You can switch seamlessly from the dark companion face into a warm stone or dark management space organized into Models, Home, Dock, Tasks, Auto, and Plugins. Every run keeps its history, checklists, execution trace, terminal receipts, and model usage on device.

## Embedded Debian Linux workspace

Inside the phone sits a sandboxed Debian 13 environment (PRoot on Android, iSH on iOS) with Python 3, pip, venv, jq, and standard command-line utilities ready out of the box. Tasks and shell execution share a persistent private workspace, so the agent can inspect files, run scripts, generate reports, and record auditable command receipts directly on the device.

![Task history and embedded Debian Linux shell receipt showing Debian GNU/Linux 13 and Python 3.13.5](preview1.png)

## Wake word and four-way live voice

Local "Hey LOOI" wake-word detection runs while the app is in the foreground, letting you start a hands-free conversation or tap straight into live voice. Voice settings switch directly between four realtime pipelines—Doubao Duplex V3, MOSS-Live, OpenAI Realtime, and Cascaded Local Voice—without restarting or rebuilding. Credentials stay protected in iOS Keychain or Android Keystore.

![Voice models settings screen showing Hey LOOI standby and four selectable voice engines](preview2.png)

## Tiered models and bring-your-own provider

A clean install works with any compatible API endpoint, and optional provider plugins add first-class connections for OpenAI / ChatGPT (API key or OAuth), Kimi, MiniMax, Xiaomi MiMo, and Zhipu / Z.AI. Models are assigned independently across main, subagent, and small role slots with explicit fallback rules.

## Mobile-to-desktop bridge and automations

When paired over a local network or encrypted channel, the optional Orca Desktop Bridge plugin links the phone to a desktop Orca workspace. You can check pairing status, monitor live RPC calls with millisecond latency, and trigger scheduled automations from the Auto tab with configurable Quiet Hours and follow-up policies.

![Orca Desktop Bridge connection and live remote call stream inside the Plugins space](preview3.png)

## Modular plugin ecosystem

Super-LOOI separates its core runtime from optional capabilities so you only enable what you use. The built-in plugin catalog spans vision tracking, developer tools, messaging and calendar connectors, model providers, and interactive stage modes—such as Vision Person Tracker, Codex, Feishu Connector, and GitLab Connector.

![Plugin catalog displaying Vision Person Tracker, Codex, Feishu Connector, and GitLab Connector](preview4.png)

## Interactive stage modes, smart home, and LOOI dock

- **AI Werewolf Judge**: A dedicated dark-mode tabletop stage mode with 6- to 12-player board presets, 360° seat scanning, on-device shield or phone-companion views, live vote tallying, and match history.
- **Smart home**: Connect Xiaomi Home or Home Assistant to group devices by room with resizable tiles, environmental telemetry, and camera monitoring, or explore the built-in offline demo with no hardware required.
- **LOOI Bluetooth dock**: Pair a physical LOOI dock over Bluetooth to control steering, head tilt, and fill light from the Dock panel—or let the agent move it during text and voice conversations. A simulation mode is included for standalone phones.

![Werewolf AI Judge tabletop setup lobby with 6 seats, 360-degree scan, and board presets](preview5.png)

## Typical workflows

- Keep a spare phone on your desk for hands-free voice questions, background task delegation, and live status checks.
- Run Python scripts, organize Markdown notes, and inspect full execution receipts inside the embedded Linux workspace while away from a laptop.
- Connect Feishu, calendar, or desktop bridges to review incoming alerts and run scheduled workspace checks.
- Control room lights and sensors directly or through natural speech, with or without a physical LOOI dock.

Super-LOOI is licensed under GPL-3.0-only. Explore the source repository at [GitHub](https://github.com/GrinZero/super-looi).
