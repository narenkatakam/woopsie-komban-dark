# Changelog

All notable changes to Woopsie Komban Dark will be documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- `assets/preview.png` — the README's hero image, which was referenced but never committed. Real VS Code workbench (code-server 4.150), TypeScript sample, JetBrains Mono 14 / 1.6 line height, rendered at 2x (3200×2000).

## [0.2.1] — 2026-07-31

### Fixed
- **Removed the 1px outlines that appeared around the sidebar, auxiliary bar, panel, and editor group.** VS Code 1.131 ships an experimental "modern UI" layout (`workbench.experimental.modernUI`, gated by `.floating-panels`) that gives each workbench part a margin and `border: 1px solid var(--vscode-surface-border)`. `surface.border` is a new color key defaulting to `foreground` at 15% alpha — on this theme that resolves to `#313236` against the `#181a1d` canvas, which is exactly the line users were seeing. The theme is seamless by design, so `surface.border` is now explicitly transparent.
- `agentsPanel.border` — same `foreground` @ 15% default, same visible line on the agents panel. Now transparent.
- `button.secondaryBorder` — `foreground` @ 15% outline sitting on top of the theme's already-filled `#3c3f41` secondary buttons. Now transparent.

### Changed
- `agentFeedbackEditorWidget.border` now matches `editorWidget.border` (`#25262a`) instead of `foreground` @ 35%.
- `commandCenter.activeBorder` and `commandCenter.inactiveBorder` now match the theme's existing `commandCenter.border` (`#2b2d30`) instead of deriving from title-bar foregrounds.

### Notes
- This is a theme-level fix: the modern-UI margins remain, but they render against the canvas colour so the layout still reads as seamless. To opt out of the new layout entirely and restore flush workbench parts, set `"workbench.experimental.modernUI": false` — the setting's registered default is `false`, but it carries `experiment: { mode: "auto" }`, so VS Code can enable it remotely without the user changing anything.
- Colour keys: 479 → 485.

## [0.2.0] — 2026-07-31

Catch-up release for VS Code 1.131. The theme was authored against the May 2026 color registry; three months of releases added new UI surfaces whose color keys the theme didn't define, so those elements fell back to VS Code's stock dark values and read as foreign against the warm palette.

### Added
- **137 color keys**, taking coverage from 342 → 479. Every key was validated against the color registry extracted from the VS Code 1.131.0 build, so there are no invented or misspelled ids.
- **Chat panel** — `chat.avatarBackground`, `chat.checkpointSeparator`, `chat.slashCommandBackground` / `Foreground`, `chat.requestCodeBorder`, `chat.editedFileForeground`, `chat.linesAdded` / `linesRemovedForeground`, `chat.thinkingShimmer`. Previously stock `#1f1f1f` panels and `#85b6ff` blue slash commands against the earth-orange accent.
- **Agents / sessions surface** — `agentsNewSessionButton.hoverBackground`, `agentsVoice.speaking*`, `agentStatusIndicator.background`.
- **Charts and gauge** — full `charts.*`, `chart.*` and `gauge.*` sets mapped onto the theme's syntax palette.
- **Activity bar (top position)** — `activityBarTop.*` was rendering stock `#E7E7E7`; now matches the side-position activity bar. Plus `activityErrorBadge` / `activityWarningBadge` backgrounds.
- **Suggest-widget symbol icons** — `symbolIcon.*` and `terminalSymbolIcon.*` remapped from Dark+ defaults to this theme's own syntax colors, so IntelliSense icons agree with the code they describe.
- **Merge editor and diff** — `mergeEditor.*` conflict/change colors and `diffEditor.unchangedCodeBackground` / `move.border` / `moveActive.border` harmonized to the theme's added/deleted/warning hues.
- **Terminal** — `terminal.initialHintForeground`, `terminalStickyScrollHover.background`, `terminalOverviewRuler.cursorForeground`, `terminalCommandDecoration.*`.
- **Base tokens with wide reach** — `disabledForeground`, `strongForeground`, `textSeparator.foreground`, `textCodeBlock` / `textPreformat.background`, `sash.hoverBorder`, `toolbar.hoverBackground` / `activeBackground`, `inputOption.hoverBackground`, `tree.tableColumnsBorder`, `minimap.background`, `editorIndentGuide.background1` / `activeBackground1`.
- Editor detail surfaces: `editorActiveLineNumber.foreground`, `editorGhostText.foreground`, `editor.placeholder.foreground`, inline values, stack-frame highlights, linked editing, fold placeholder, and the grey `editorOverviewRuler.*` word/selection highlights.

### Deliberately left stock
- **`debugIcon.*` (15 keys)** — the run/stop/pause/step colors encode debugger state; retinting them to the palette costs more in meaning than it gains in coherence.
- **`scmGraph.*` (9 keys)** — VS Code ships a colorblind-safe categorical palette for branch lines. Not worth overriding.
- **`editorIndentGuide.background2–6` and `editorBracketPairGuide.*`** — default to fully transparent by design; they only activate with bracket-pair colorization, which this theme sets separately.
- Alias-defaulting keys (229 of the 600 undefined) already resolve to colors this theme sets, so they self-correct and need no entry.

### Notes
- No existing color value was changed; this release is purely additive. Syntax highlighting, `tokenColors`, and `semanticTokenColors` are untouched.
- `engines.vscode` stays at `^1.85.0` — older VS Code versions simply ignore color ids they don't know.

## [0.1.1] — 2026-05-06

### Changed
- **UI accent migration: blue → Anthropic-influenced earth orange.** Primary accent `#548af7` → `#d97757`; hover variants `#7cacf8` → `#e89378` and `#6d9df8` → `#c8694a`. Affects buttons, links, active borders, badges, progress bars, find match borders, peek view borders, status bar remote indicator, info icons, and all alpha-shifted variants.
- **Function name color preserved** at `#56a8f5` (sky blue) to maintain syntax distinguishability against the new orange UI accent. Functions remain visually distinct from keywords (`#cf8e6d`) and decorators (`#bbb529`).
- README and package description updated to reflect the new accent palette.

### Notes
- Bracket pair colors unchanged (still rainbow: orange/magenta/cyan/sage/amber/blue) — keeping the JetBrains-style nested-scope visualization.
- No syntax highlighting changes beyond the function-color preservation note above.

## [0.1.0] — 2026-05-06

### Added
- Initial release — Woopsie Komban Dark color theme for VS Code.
- Full UI palette (editor, sidebar, panel, tabs, status bar, terminal, notifications, peek view, diff editor, notebook, settings, debug toolbar).
- Syntax highlighting via `tokenColors` and `semanticTokenColors` for JavaScript / TypeScript, Python, Go, Rust, HTML / CSS, JSON, YAML, Markdown, Shell.
- Terminal ANSI palette matched to the theme.
- MIT license.

### Inspired by
- [easemate IDE](https://x.com/easemate) — original aesthetic direction.
- [Islands Dark by @bwya77](https://github.com/bwya77/vscode-dark-islands) — VS Code palette this theme adapts from.
- JetBrains Darcula — broader syntax highlighting tradition.

### Notes
- Color theme only. No CSS injection, no Custom UI Style dependency, no install scripts. If you want the floating-panel / glass-effect aesthetic, install Islands Dark directly.
