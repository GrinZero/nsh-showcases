# Boop

Boop is an open-source personal AI assistant running on your own DeepSeek Harness, on your Mac or on a server of your own. You talk to it from your iPhone, Android phone or browser while your computer does the work—including after you close the app.

Built with Native Shell across four platforms: iOS, Android, macOS (the native desktop companion window) and Web.

## Generative UI on Native Shell

When an answer is better than a wall of text, Boop uses Native Shell's two-layer Generative UI instead of dropping you into a static reply or a WebView:

- **Inline native cards** right inside the chat thread for quick structured interactions—choices, forms, progress checklists, tables and summaries.
- **On-the-fly native mini-apps (`.nshpkg`)** when a task calls for a real interactive tool: an OpenStreetMap weekend route planner with numbered stops and day filters, a `<Canvas>` donut-and-bar trip budget splitter with live per-person controls, calculators, or bespoke project trackers. Boop writes, type-checks, compiles and cryptographically signs each `.nshpkg` module on your computer, and your phone verifies and renders it natively.

## Pairing and privacy

Pair once by scanning the code shown in Boop on your Mac or server and confirming four matching emoji. There is no hosted account, and traffic between your phone and computer stays end-to-end encrypted through TailPocket across local Wi-Fi, direct peer-to-peer, your own relay or Tailcat. A built-in demo mode lets you explore the interface before connecting a computer.

## What else it does

- **One assistant, one thread.** Talk to a single assistant in your main thread and open side chats for separate projects, with a live status line under its name showing what it is doing right now.
- **Explicit approvals.** Anything hard to undo pauses at a pinned approval card describing what will happen, with options to decline, allow once, allow for this task or always allow. Multiple waiting requests page cleanly above the composer.
- **Inspectable memory.** View everything Boop remembers about you, edit or forget individual lines, or export and import memory as a single file.
- **Discover, goals and reminders.** One tab gathers pending approvals, active goals with multi-step plans, upcoming scheduled checks and reminders, and daily ideas.
- **Its own tools and MCP connectors.** Runs with a sandboxed shell, files, web search, a real browser with persistent logins, a Library of everything it produced, and any MCP server you connect.

## Design and languages

Warm light and dark themes across phone, tablet and browser, with optional local diagnostics and seven interface languages: English, Simplified Chinese, Traditional Chinese, Spanish, Japanese, Korean and Russian.

## Links

- [Website](https://boop.jingtao.io)
- [Source code](https://github.com/jt-wang/boop)
