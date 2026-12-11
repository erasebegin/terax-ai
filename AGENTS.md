# AGENTS.md

Project architecture and contribution rules live in [TERAX.md](TERAX.md) and [CONTRIBUTING.md](CONTRIBUTING.md). This file tracks active feature work and decisions made in this session.

## Active feature: Workflows

**Goal**: Add a "Warp Workflows"-like feature — saved, parameterized terminal commands with a searchable palette UI.

### Feature summary

- Save commands with `{{placeholder}}` variables
- Open palette (Cmd/Ctrl+Shift+P), search by name/description, select workflow
- Fill variables via inline form, command gets inserted into active terminal
- Optional: enum dropdowns for variables (e.g., environment = dev | staging | prod)
- Optional: linked placeholders (edit one `{{var}}`, all identical vars update)

### Decisions made

- **Storage**: App store (JSON via `tauri-plugin-store`) — no new Rust code needed. Not git-shareable in first iteration. YAML file support can be layered later.
- **Scope**: TBD — options presented were MVP (palette + insert), MVP + editor UI, or full feature with cursor-linked placeholders. User deferred selection.

### Architectural context (from TERAX.md)

Relevant existing systems:
- **`cmdk`** already in `package.json` — command palette primitives ready to use
- **AI snippets/skills** in `src/modules/ai/` — reusable prompt fragments, similar concept to workflows
- **Settings store** via `tauri-plugin-store` at `terax-settings.json` — can co-locate workflow data
- **Shortcuts** registry in `src/modules/shortcuts/` — global keybindings
- **Terminal sessions** in `src/modules/terminal/` — `TerminalStack` + xterm.js, commands can be written to active PTY session

### Proposed module layout

```
src/modules/workflows/
  index.ts          // barrel export
  types.ts          // Workflow, WorkflowVariable types
  store.ts          // Zustand store + tauri-plugin-store persistence
  parser.ts         // Parse {{var}} placeholders from command strings
  palette.tsx       // cmdk-powered search palette
  runner.tsx        // Variable-fill form, inserts command into terminal
  components/
    WorkflowCard.tsx
    VariableInput.tsx
```

### Integration points

- **Terminal**: `TerminalStack` needs a `writeToActiveSession(text: string)` method or equivalent
- **Shortcuts**: Register `workflows.palette` shortcut (Cmd/Ctrl+Shift+P or similar)
- **AI**: Workflows could be suggested by AI agent or invoked as tools (future)

### Issue

**https://github.com/crynta/terax-ai/issues/159** — awaiting maintainer ack.

### Next steps

1. Wait for maintainer feedback on #159
2. Finalize scope based on discussion
3. Create `feat/workflows` branch
4. Draft `Workflow` type + store
5. Build palette UI
6. Build runner/variable form
7. Integrate with terminal write path
8. Open PR (draft early if want mid-flight feedback)

## Active feature: Tab tidiness (drag reorder + rename)

**Goal**: Drag-to-reorder tabs horizontally in the tab bar. Right-click → rename with inline text input. New tabs appear adjacent to current tab (like Warp).

### Feature summary

- **Drag reorder**: Click and drag a tab to change its position. Visual feedback during drag. Order persists across restarts.
- **Right-click rename**: Context menu with "Rename" option → inline input to override auto-generated tab title. Falls back to default (cwd-derived) when user hasn't set a title.
- **Smart new tab placement**: New tabs insert after the current tab, not at end of row. Configurable preference.

### Architectural context

- Tab model in `src/modules/tabs/` — `useTabs` holds tab list array + active id
- Tab order = array position
- Drag-and-drop: HTML5 drag API preferred (no new dependency; bundle is ~7 MB)
- Rename title stored per-tab; auto-generated title remains the fallback

### Issue

**https://github.com/crynta/terax-ai/issues/186** — awaiting maintainer ack.

## Also tracking

- **#134** Persistent terminal sessions (tab layout restore) — commented support, willing to collaborate.

## Session rules

- **Check existing issues before creating a new one**: Always run `gh issue list --repo crynta/terax-ai --search "<keywords>" --state all` first. Avoid duplicates.
- **Never post to GitHub without approval**: Always present the full content (issue, comment, PR description, or any public-facing text) to the user before posting. Never run `gh issue create`, `gh issue comment`, `gh pr create`, or any other public-facing GitHub action until the user confirms the contents.
- **Avoid AI writing tells in public text**: Strip em dashes (—), excessive adverbs, puffery, and other LLM-typical patterns. Prune vague attributions ("experts argue", "notably"), rule-of-three lists, "-ing" sentence tails ("highlighting...", "showcasing..."), formal transitions ("Moreover", "Furthermore"), and hedged enthusiasm ("I'd be happy to", "feel free to"). Write direct, plain English. When unsure what qualifies as an AI tell, consult the Wikipedia guide on the topic.
