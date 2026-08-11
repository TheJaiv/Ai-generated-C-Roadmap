# C, From the Metal Up — course tracker

Single self-contained HTML page. No build step, no dependencies, no network calls —
the 7 IBM Plex font faces are embedded as base64, so it works offline and opens
straight from the filesystem.

    open index.html

Published copy: https://claude.ai/code/artifact/b14622fd-3211-440c-a268-a4f784f64c4d

## Editing the curriculum

All content lives in one `const DATA = [...]` array inside the `<script>` block at
the bottom. Each module is:

```js
{ addr: "01", title: "...", sub: "...", gap: false, items: [ ... ] }
```

Each item is one checkbox row:

| field  | meaning                                                            |
|--------|--------------------------------------------------------------------|
| `k`    | `read` \| `watch` \| `drill` \| `build` \| `alt` — sets the chip and colour |
| `t`    | the row title                                                       |
| `h`    | hour estimate; drives the progress meter and the ETA                |
| `src`  | chip text (`Beginner C`, `LC 509 · Easy`, `Beej's Guide`, …)        |
| `href` | optional link on the title                                          |
| `note` | indented explanatory line (accent rule)                             |
| `why`  | indented line used on `alt` items to justify leaving Sorber         |

Totals in the footer are hardcoded — update them if you add or remove items.

## Progress state

Stored in `localStorage` under `c-metal-up-v2`:

```js
{ checked: { "1-4": true, ... }, closed: { "0": true }, pace: 12, seed: 1 }
```

Checkbox ids are `"<moduleIndex>-<itemIndex>"`, so **inserting an item into a module
shifts every later checkbox in that module.** Add to the end of a module's `items`
when you can, or expect the ticks below it to slide by one.

`seed: 1` is the one-time migration that marked module 00 complete. Bumping the
number in that block re-runs a seed; leaving it alone never touches saved progress.
The "Up next" badge is computed at render time from the first unfinished module —
nothing to maintain.

## Republishing after an edit

Ask Claude to publish `index.html` to the artifact URL above. Passing that URL keeps
the same link; without it a new one is minted.
