# Troubleshooting — when something looks off 🔧

Most problems are one of a handful of cases. Work top to bottom; the first matching section is
almost always your issue.

---

## "My screen looks completely vanilla — nothing changed"

The engine didn't take over this screen. Reasons, most likely first:

1. **The file name doesn't match a known key.** `containers/my_anvil.json` won't work — it must be
   exactly `containers/anvil.json`. See the key list in [Creating a Container](https://github.com/dcqout/dcqinvcore/wiki/Creating-a-Container).
2. **The pack isn't enabled** (or is below another pack that also defines that screen — remember
   `containers/*.json` is *highest-priority-only*).
3. **You edited the wrong copy** — e.g. the mod's bundled `src/main/resources/...` instead of your
   own pack, or a file outside `assets/dcqinv/map/`.
4. **You didn't reload.** Press **F3+T**.

Quick test: change a label's `"text"` to `"Hello!"` and reload. If *that* doesn't show, it's a
loading/key problem, not your layout.

---

## "I got a warning in the log"

dcqinv logs its own lines prefixed `[dcqinv]`. Open your log and search for them. Common ones:

| Warning | Plain English |
|---------|---------------|
| `unknown id 'x'; skipped` | You used an `id` that isn't a known widget/object *or* a `textures.json` prefab, and it isn't a path-like id (a path like `dcqinv:backgrounds/default` resolves as a raw texture instead). Check spelling and namespace (`dcqinv:` is added automatically to bare ids). |
| `raw texture path 'x' not found in the GUI atlas` | A path-like `id` (raw texture) has no PNG at `assets/<ns>/textures/gui/sprites/<path>.png`. Add the PNG or fix the path. |
| `Cannot override type for object 'x'. Ignoring.` | You put a `"type"` on a row whose `id` is an object. Objects already know their type — **remove the `type`**. |
| `background 'x' not found` | A `container.background` points at a prefab missing from `textures.json`. |
| `textures.y: prefab 'z' not found` | A widget's `"textures": { "y": "z" }` references a missing prefab. |
| `tab: unknown creative tab type 'x'` | Your `conditions: { "tab": ... }` includes a value that isn't `category`/`inventory`/`hotbar`/`search` or a number. |
| `unknown condition 'x'; ignored` | A `conditions` key isn't a registered condition id (built-ins: `tab`, `shulker_color`). Check spelling — the element itself still loads. |
| `unknown argument 'x' (declared: ...)` | You passed an argument the widget's schema doesn't declare — it's dropped with this warning (e.g. `tooltip` on `beacon_effect_button`). Copy the arg list from the reference pages. |
| `slot row declares both 'cyclic' and 'empty'` | Pick one — `cyclic` wins, `empty` is dropped. |
| `screen_overlay object gives only one of 'top'/'bottom'` | You wrote `{ "top": "…" }` without `bottom` (or vice versa); the missing side uses vanilla's default. |

One malformed element or file produces a warning and is **skipped** — the rest of your pack still
loads. That's by design, so a single typo never blanks the whole GUI.

---

## "The slot is in the wrong place / items don't line up"

Almost always one of:

- **`spacing` vs `start`.** A pattern grid places cells at `start + col*spacing`. For slots that's
  usually `18`, not `1`.
- **`axis` confusion.** Coordinates default to TOP_LEFT `(0,0)` = top-left of the image. If you
  expected a different corner, set `axis`.
- **`offset` moves the *picture*, not the item.** `offset: [-1, -1]` nudges the slot sprite so it
  lines up with vanilla's 18×18 frame; it does **not** move the item. If items look shifted but the
  frame is right (or vice versa), you're fighting the wrong coordinate.

---

## "The whole window is too dark / the panel is tinted weirdly"

- Dark *everywhere* → check `screen_overlay` (the full-screen dim). `false` turns it off; a color
  string tints it; `true`/absent = vanilla.
- The *panel itself* tinted → check `overlay` (the image-rectangle tint). Remove it for none.

These are two different fields; see [Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON#overlay--tint-inside-the-screen)
for the distinction.

---

## "My animated widget (brew, list, beacon buttons) doesn't move"

- Confirm the widget `id` is correct and the screen matches (e.g. `brew` only animates on
  `brewing_stand`; on any other screen it no-ops).
- For list widgets, copy the dev pack's geometry args — many have tuned defaults and an empty arg
  set can leave them parked at `(0,0)`.
- For `cyclic` slots, the icons only show when the **slot is empty**; a filled slot freezes the
  cycle (that's vanilla behavior).

---

## "I added a new widget id in objects.json and it does nothing"

You can't create a widget from JSON — the id must match a Java class registered by the mod. A
made-up id is warned and dropped. To add a real widget you need Java; see
[Creating an Object](https://github.com/dcqout/dcqinvcore/wiki/Creating-an-Object).

---

## Still stuck?

1. Reload with **F3+T** and re-read the `[dcqinv]` warnings — they name the file and field.
2. Compare your file to the example resource pack's equivalent in its
   `assets/dcqinv/map/containers/` (download link in [Home](https://github.com/dcqout/dcqinvcore/wiki/Home)). The example pack is always a
   working reference; diff against it.
3. For widget arguments, the [Widget Reference](https://github.com/dcqout/dcqinvcore/wiki/Widget-Reference) and
   [Object Reference](https://github.com/dcqout/dcqinvcore/wiki/Object-Reference) list exactly what each one accepts.

Most issues are a mismatched key, a missing prefab, or a `type`/`offset` mix-up — all quick fixes. 🛠️
