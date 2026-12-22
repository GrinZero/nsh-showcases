# Super-LOOI

Super-LOOI turns an iOS or Android phone into a desk companion and personal AI agent built with Native Shell (NSH), TSX, and Rust. It stays dark on your desk with animated eyes, wakes to "Hey LOOI," and opens into a workspace for tasks, voice, Linux execution, smart home devices, Bluetooth dock control, and plugins.

![Super-LOOI companion screen with animated eyes and a live thinking task pill](preview0.png)

## Companion face and live tasks

The companion screen includes 72 expressions for idle, listening, thinking, speaking, emotion, and dock states. Blinks, gaze, and subtle motion react to active work, and a status pill tracks running tasks on the face view.

From the face view, open the light or dark management space organized into Models, Home, Dock, Tasks, Auto, and Plugins. Run history, checklists, traces, receipts, and model usage stay on device.

## Embedded Debian Linux workspace

A sandboxed Debian 13 environment (PRoot on Android, iSH on iOS) runs inside the app with Python 3, pip, venv, jq, and standard command-line utilities preinstalled. Tasks and shell execution share a persistent workspace so the agent can inspect files, run scripts, and save command receipts.

![Task history and embedded Debian GNU/Linux 13 shell receipt with Python 3.13.5](preview1.png)

## Live voice and models

Local "Hey LOOI" wake-word detection runs while the app is open in the foreground. Switch between Doubao Duplex V3, MOSS-Live, OpenAI Realtime, and Cascaded Local Voice directly in settings. Credentials are stored in iOS Keychain or Android Keystore.

A clean install connects to any compatible API endpoint. Optional provider plugins add OpenAI / ChatGPT, Kimi, MiniMax, Xiaomi MiMo, and Zhipu / Z.AI, with separate main, subagent, and small model slots and fallback rules.

## Plugins, bridges, and hardware

Optional plugins keep the core runtime small. The catalog covers vision tracking, developer tools, messaging and calendar connectors, model providers, and stage modes such as Vision Person Tracker, Codex, Feishu Connector, GitLab Connector, Orca Desktop Bridge, and AI Werewolf Judge.

![Plugin catalog showing Vision Person Tracker, Codex, Feishu Connector, and GitLab Connector](preview2.png)

- **Smart home**: Group Xiaomi Home or Home Assistant devices by room with resizable tiles and camera status, or try the offline demo.
- **LOOI Bluetooth dock**: Control steering, head tilt, and fill light from the Dock panel or by voice; simulation mode works without a dock.

Super-LOOI is licensed under GPL-3.0-only. Source code: [GitHub](https://github.com/GrinZero/super-looi).
