# SWTOR Combat Style Planner — handoff for Claude Code

Owner: SourApple. Project file: `SWTOR Combat Style Planner.html` — one self-contained HTML file (about 8 MB, all icons inline as base64). Open it from the folder you start Claude Code in. Header credit: "created by SourApple". Footer reads "PATCH 8.0".

Working style SourApple wants: keep token usage low, one combined script per step, short replies, report only what matters. Send the updated file back after each change. SourApple writes no code and supplies data as per-class CSVs plus icon archives (.rar, 52x52 PNGs named after the ability).

## Status
- All 16 classes have their discipline data (talent rows) and icons.
- Base Skills / Passives box (right-hand column) is imported for: Guardian, Juggernaut, Sentinel, Marauder, Shadow, Assassin, Sage, Sorcerer, Scoundrel.
- Still placeholders: **Mercenary** (5 "Description not yet added." entries). Not yet imported: **Commando, Sniper, Gunslinger, Operative, Powertech, Vanguard** (check `BASE_SKILLS` for exactly which keys exist).
- 8.0 row: every tree has an extra top row at **level 83**, with one spec active (centre column) and one passive (right column).
  - Done: **Mercenary, Marauder, Sentinel, Juggernaut, Assassin, Sorcerer, Sniper, Operative, Powertech, Guardian, Shadow, Sage** (all 3 trees each). These 83 rows came from SourApple's debug edits, baked in `#debug-edits-baked`.
  - All other trees show blank "Not yet added" placeholders. **Commando / Gunnery** mirrors Arsenal and has not been done. Ask SourApple before copying.
- Debug edit mode (Ctrl+Shift+D or `#debug`): edit/add/delete tiles, per-slot icons (`icon` field on an item wins over `iconFor`), existing-icon picker, near-duplicate warning. Edits are op lists in localStorage (`swtorDebugOps`); SourApple exports `swtor-debug-edits.json`. To bake: append the exported ops verbatim (keep their `id`s so the browser copy is dropped) to the JSON in `<script id="debug-edits-baked">`, escaping `<` as `\u003c`.

## Code map (search the file for these names)
- Data: `ALL_DATA[class][disc] = {name, role, blurb, nodes}`. Each node is `{title, level, options:[{name, desc, tag, replaces?}]}`. Choice levels are 23, 27, 39, 43, 51, 64, 68, 73.
- `ALL_DISC_BASELINE[class][disc]`: the spec actives, `{level, name, slot, desc, replaces?}`.
- `ALL_DISC_BASELINE2[class][disc]`: the passives for the right column, `{level, name, desc, replaces?}`.
- `TREE_LEVELS`, `NEW_ROW_LEVEL = 83`, `buildRows()`: the row model. `buildRows` adds blank placeholders at the 83 row when a tree has none, so real data in either baseline table at level 83 overrides them.
- `CHOICE_LEVEL_SEQUENCE`, `isRowUnlocked`, `isRowAvailable`, `buildAnchorChain`: unlock rules and connector chain.
- `DISC_THEME`: colour theme per discipline (`theme-blue/orange/green/red/indigo/yellow`).
- Icons: `const ICON_<slug>='data:image/png;base64,...'` lines, the `REAL_ICONS` map (lowercase ability name to const), `CLASS_ICON_OVERRIDES[class]` for art that differs from another class's same-named ability, and `iconFor(name, ctx)`. An icon whose art is within a mean difference of about 8 (52x52 RGB) of an existing one reuses it. Genuine duplicates are common because the game reuses art.
- Base box: `BASE_SKILLS[class] = [{level, name, desc, passive?:true, by?:{<discKey>:{name?, desc?, hide?}}}]`, `renderBaseColumn()`, `syncBaseHeight()`.
  - Up to 6 skills per row. A level with more than 6 is split evenly across lines, and its level number is shown once, centred.
  - Rows scroll after 13 grouped rows. With no tree open the box is the height of one tree (790px).
  - A skill a spec ability/passive `replaces` is hidden for that spec, and otherwise gets a yellow dot with "Changes with spec" in the tooltip. `by` handles spec-only skills (hide for the other specs) and per-spec text (for example Mass Mind Control).
- Layout: UI is scaled by `uiScale()`. The tree columns are 330px wide in Expand All and the base column is 393px. Tiles are 42px (38px in Expand All) after the 8.0 row was added. The "All Classes / Republic / Empire" buttons sit in the header row, top right.

## Import conventions
- CSV columns: `Section, Discipline, Level, Name, Active/Passive, Description`. A Discipline of `ALL <CLASS>` means every spec; a spec name means that spec only; `A & B` means both.
- Description tokens: `<<1>>` becomes `X`; `<<n[%d seconds/%d second/%d seconds]>>` becomes `X seconds`; other `<<n[...]>>` becomes `X`.
- "Replaces <Name>." in a description becomes the `replaces` field.
- Sheets sometimes contain copy-paste errors (wrong class name in the Discipline column, wrong resource, another class's ability). Flag them to SourApple instead of silently fixing them.
- Spec keys used in `by` are the disc keys in `ALL_DATA[class]`, for example Guardian `defense_guard / vigilance / focus_guard`, Marauder `annihilation / carnage / fury_mar`, Sentinel `watchman / combat_sent / concentration`, Shadow `kinetic_combat / infiltration / serenity`, Assassin `darkness / deception / hatred_sin`, Scoundrel `sawbones / scrapper / ruffian`.

## Tooling to rebuild (the old scripts were lost)
- RAR extraction: `node-unrar-js` (npm) works. Extract each archive into its own empty folder.
- Testing: jsdom for data and JS errors, Playwright chromium for layout checks and screenshots. Checks used each time: no JS errors, no missing icons (`iconFor(...).type === 'img'` for every base skill), row counts per spec, and for the trees 14 rows with 2 tiles in the 83 row for all 16 classes.
- Icon registration: fingerprint at 52x52, reuse near-duplicates, add a class override when same-named art differs, and make sure the previous `REAL_ICONS` entry ends with a comma before appending.

## Open questions for SourApple
- Real names, icons and descriptions for the level 83 abilities in every other tree.
- Whether Commando / Gunnery should mirror Arsenal's new 83 row.
- Corrected text for Sentinel's Searing Saber and Fervor (the sheet text looked copied from Marauder: "bleed effects", Vicious Slash etc.).
- Whether Focus Guardian's Shii-Cho Mastery should replace Shii-Cho Form.
- (Settled, not a question) Powertech / Advanced Prototype 83 active has no `replaces` and odd wording on purpose: it matches the in-game text. Leave it unless the devs fix it.
