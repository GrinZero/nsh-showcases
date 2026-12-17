# Comonad

Much of the time we no longer write code; we read what an agent wrote. Comonad is a lightweight code browser built for that reading. It opens a folder instantly, shows the code by default, and keeps everything else one keystroke away.

## Review what changed

The Changes panel lists what changed since the last commit, grouped by folder, with added and removed line counts. Open a file to see its diff, or read it whole with marks in the gutter beside every line that changed. Files reload as they change on disk, so you can watch an agent work. A location picker moves between worktrees and branches, and browses any branch read-only from git objects, without a checkout.

## Annotate without editing

Comment on a range of lines, or suggest an insertion or a deletion, the way you would in a shared document. A comment can be a plain remark, a question or a change request. Annotations live outside the files, one set per repository and branch, so they never conflict with the agent's edits. When you are done, copy all pending annotations as structured text, or let the agent fetch them over MCP. Annotations already sent are listed apart, with when they were sent.

## Read Markdown and Obsidian vaults

Agents write plans, specs and reports in Markdown. Comonad renders them, shows their source, or both side by side, scrolling together. Obsidian vaults open as they are: wikilinks, embeds, callouts, properties and tags render, links resolve across the vault, and the Links view shows the notes that link to the one you are reading.

## Read code by its structure

An outline, Go to Symbol in the file or the folder, Go to Definition and Find References, folding and a sticky header come from tree-sitter grammars. No language server runs, so a large folder is ready the moment it opens.

## Move around quickly

Quick Open finds files by fuzzy name. Back and forward retrace where you have been, across files and folders. There are no tabs: each file keeps its place, view mode, find query and unsaved edits while the folder is open.

## Edit when you need to

The editor has a familiar command set: multiple carets, find and replace with regular expressions, line moves, folding and keybindings you can change. A Vim keymap is available. Saving is always by hand, and the file on disk stays the single source of truth.

## Native

Comonad is built with Native Shell and Rust: a native window, a toolbar that doubles as the title bar, rendering tested at 120 Hz, and no browser engine underneath.

Learn more at [comonad.app](https://comonad.app/), or read the source on [GitHub](https://github.com/hisea/comonad).
