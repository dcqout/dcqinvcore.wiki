# Containers JSON — the screen language 🧩

This is the page you'll come back to the most. A container file describes **one screen**: its
size, its background, and the list of *elements* drawn on it. Once this clicks, every other screen
is just a variation.

Don't try to memorize it. Read the first half to understand the shape, skim the field tables, and
copy the dev pack when in doubt.

---

## The file envelope

Every container file looks like this:

```json
{
  "container": {
    "size": [176, 166],
    "background": "background",
    "screen_overlay": true
  },
  "pre_elements":  [ ],
  "elements":      [ ],
  "post_elements": [ ]
}
```

Four parts:

- **`container`** — screen-wide settings (size, background picture, overlays). Required-ish; at
  minimum you'll usually set `size` and `background`.
- **`pre_elements`** — drawn *first* (backgrounds, panels). Think of it as "behind everything."
- **`elements`** — the main content (slots, labels, widgets).
- **`post_elements`** — drawn *last* (almost always the player's inventory via a template).

The three element arrays use the **exact same row grammar**, so anything you can write in `elements`
you can also write in `pre_elements` or `post_elements`.

---

## The `container` block

| Field | Type | Default | What it does |
|-------|------|---------|--------------|
| `size` | `[w, h]` | background's size | The image size in pixels. Match your background PNG. |
| `background` | prefab key | — | The main background picture (a `textures.json` key). |
| `overlay` | `"#AARRGGBB"` | none | A solid color tint over the *image rectangle* (the blue enchanting glow). |
| `screen_overlay` | see below | vanilla dim | The full-screen world-dim gradient behind the GUI. |

### `overlay` — tint *inside* the screen
A color like `"#80FF0000"` (half-transparent red) painted across the whole `[0,0]→[w,h]` image
area. Use it for a per-container mood (enchanting table's bluish tint). It lives in *image-local*
space — it moves and scales with the GUI.

### `screen_overlay` — dim *the whole window*
This is the dark gradient vanilla paints behind every in-game container. dcqinv would normally
wipe it out (we cancel vanilla's background draw), so we re-add it for you. It accepts:

- `true` *(or absent)* → the vanilla-faithful dim. Every dev-pack container ships `true` so you can
  see it's on.
- `false` → no dim at all (opt out).
- `"#AARRGGBB"` → a single solid full-screen tint (top and bottom the same color).
- `{ "top": "#..", "bottom": "#.." }` → a gradient from one color at the top to another at the
  bottom. Omit one side and it falls back to vanilla's constant (with a warning).

> ⚠️ **The classic mix-up:** `overlay` tints the *little GUI box*; `screen_overlay` dims the
> *entire Minecraft window* around it. They are completely different things and you'll often use
> only one. If your screen looks "too dark everywhere," check `screen_overlay`; if the *panel
> itself* is tinted, check `overlay`.

---

## Elements: the row grammar

Every row is a JSON object. How dcqinv understands a row follows a simple priority list (the
"resolver"):

1. Has `"template"`? → it's a **template include** (expand in place).
2. Has an `"id"` that names a known **widget/object**? → it's that widget. *(A `type` here is
   ignored with a warning.)*
3. Has an `"id"` that names a known **texture prefab**? → it's a picture (or a slot, depending on
   the prefab's type; you may override with `"type":"slot"`).
4. Has an `"id"` that is **path-like** (contains `/`, e.g. `dcqinv:backgrounds/default`) but no
   widget/object or prefab matched? → it's a **raw texture** — the id IS the sprite path
   (`raw_texture` object; see [Object Reference](https://github.com/dcqout/dcqinvcore/wiki/Object-Reference)).
5. Has a bare `"type"` (`"slot"` / `"texture"`)? → use it directly.
6. Has `"text"` but no id? → it's a **label**.
7. Otherwise → warning, row skipped.

So in practice you write `"id": "label"`, `"id": "standard_slot"`, `"id": "brew"`, etc., and dcqinv
figures out the rest.

---

## Shared element fields

These work on almost every row:

| Field | Meaning |
|-------|---------|
| `id` | which prefab / widget / object this row is |
| `type` | local override: `"slot"` or `"texture"` (only meaningful on texture prefabs) |
| `template` | include a template by name (mutually exclusive with `id`) |
| `x`, `y` | position in image-local pixels (top-left origin by default — see `axis`) |
| `axis` | how `x`/`y` are interpreted (see below) |
| `offset` | `[-1, -1]` — nudges the *picture* only, **not** the item |
| `text`, `color`, `shadow`, `centralized`, `center_x` | label text options |
| `textures` | `{ "alias": "prefab" }` — named sub-pictures for widgets |
| `slot_index` | force a specific menu slot (advanced; see binding math) |
| `empty` | a picture to show in an empty slot |
| `cyclic` | animated cycling empty-slot icons (advanced) |
| `conditions` | `{ "<id>": args }` per-element show gate — AND-combined, all must pass (advanced) |
| `pattern`, `start`, `spacing` | draw a grid of elements (see patterns) |

---

## Patterns — draw a grid without typing 30 rows

A `"pattern"` is an array of strings; every `#` becomes one element. `start` is the top-left
pixel; `spacing` is the gap between cells — a single number for both axes, or `[stepX, stepY]`
for a different horizontal/vertical gap (default 1, but slots are usually 18).

From the dev pack's `crafting_table.json`:

```json
{
  "id": "standard_slot",
  "type": "slot",
  "offset": [-1, -1],
  "pattern": ["###", "###", "###"],
  "start": [30, 17],
  "spacing": 18
}
```

That's the 3×3 crafting grid in three lines instead of nine. The first `#` lands at `(30, 17)`,
the next at `(48, 17)`, the row below at `(30, 35)`, and so on.

---

## `axis` — where the origin is

Coordinates default to **TOP_LEFT**: `(0,0)` is the top-left corner of the image, `x` grows right,
`y` grows down — the normal GUI convention. The other values let you anchor differently:

- `0` = RAW (literal pixel, no anchoring math)
- `1` = TOP_LEFT (default)
- `2` = BOTTOM_LEFT
- `3` = TOP_RIGHT

You'll almost always leave it at the default `1` (or just omit it). It matters mainly for
full-width elements like the centered crafting-table title, which uses `"centralized": true`.

---

## Slot binding math (the part everyone asks about)

When dcqinv draws slots, it has to know *which menu slot* each one is — slot 0, slot 1, … That
mapping is automatic and follows one rule:

> A running counter starts at 0 for the `elements` layer. **Every** slot row advances the counter
> by one — whether or not you set `slot_index`. If you *do* set `slot_index`, that row uses your
> number instead of the counter's, but the counter still moves on.

Consequences that trip people up:

- **Pattern order = slot order.** The 3×3 grid above fills slots 0,1,2,3,4,5,6,7,8 in reading
  order because that's the order the `#` cells are generated.
- **`pre_elements` don't count.** Backgrounds carry no items, so they don't touch the counter.
- **`post_elements` continue the count.** That's why the player-inventory template lines up after
  your custom slots — it picks up where the counter left off. (On screens like the creative
  inventory, slots are placed explicitly with `slot_index`, so order is hand-controlled.)
- **Explicit override doesn't pause the counter.** If you set `slot_index: 9` on one row, the next
  auto-row is still 10, 11, 12… not 0 again. This is what makes the crafter's result slot (index 9)
  coexist with the auto-counted grid.

Rule of thumb: **don't set `slot_index` unless you have a specific reason.** Let the counter do its
job; declaration order = slot order.

---

## `empty` — a picture for empty slots

A slot can show a faint picture when it's empty (like the armor icons in the creative inventory):

```json
{ "id": "standard_slot", "type": "slot", "slot_index": 5, "empty": "armor_helmet" }
```

`empty` is shorthand for `"textures": { "empty": "armor_helmet" }` — it points at a prefab and
dcqinv centers that prefab in the 16×16 slot when the menu slot has nothing in it. Vanilla's own
empty-slot icon is suppressed for that slot, so you don't get a double image.

---

## `cyclic` — animated empty-slot icons

Some vanilla slots cycle through little pictures when empty (the smithing table's template slot).
You opt in with a block:

```json
{
  "id": "standard_slot",
  "type": "slot",
  "slot_index": 0,
  "cyclic": {
    "intervals": [30],
    "textures": [
      "minecraft:container/slot/smithing_template_armor_trim",
      "minecraft:container/slot/smithing_template_netherite_upgrade"
    ]
  }
}
```

- `textures` — the atlas sprites to cycle through (full `minecraft:…` names here, not prefab keys).
  An empty list `[]` means "let the screen fill them in dynamically" (vanilla smithing does this).
- `intervals` — how many ticks each icon shows; the last value repeats for the rest. Default `[30]`.
- `transition` — crossfade length in ticks. Default `4`.

> 🚫 **`cyclic` and `empty` don't mix.** If you put both on one slot, `cyclic` wins and `empty` is
> dropped (with a warning). Pick one behavior per slot.

You opt *out* by simply not writing the `cyclic` block — there's no `"false"` toggle in JSON.

---

## `conditions` — show an element only when its gates pass

An element row may carry a `conditions` object: a map of **condition id → args**. The element is
drawn (and, for widgets, clickable) **only when every declared condition passes** (AND-combined).
No `conditions` = always shown.

```json
{ "id": "creative_search_box", "conditions": { "tab": ["search"] } }      ← only the Search tab
{ "id": "some_decoration", "conditions": { "tab": ["category", "hotbar", "search"] } }
{ "id": "one_named_tab", "conditions": { "tab": 3 } }                     ← the 4th tab by position
{ "id": "red_shulker_decor", "conditions": { "shulker_color": ["red"] } } ← red shulker boxes only
```

The two built-in conditions:

- **`tab`** — creative tabs only. Args: a **type** string (`category`, `inventory`, `hotbar`,
  `search`), an **ordinal** number (0-based position in the tab list — the same numbering the
  `creative_tab` widget's `index` arg uses), or an **array** of either (type OR ordinal matches).
- **`shulker_color`** — shulker box screens only. Args: a **color name** (`"red"`), a `DyeColor`
  ordinal (number), or an **array** of either. The color is captured when the box opens; a plain,
  undyed shulker reports no color, so it never matches a named color.

Condition semantics: a condition that *doesn't apply* to the current screen **fails** — `tab`
hides the element off-creative, `shulker_color` hides it outside a shulker box. That's
unobservable in practice (these conditions only appear in the matching containers), but it keeps
the system uniform: a condition that can't apply is a failing condition.

A malformed condition is non-fatal: unknown condition ids warn and are skipped, and a known
condition whose args fail to parse is skipped too — the rest of the element loads.

Modders can register **custom conditions** in Java with the same JSON shape
(`ConditionRegistry.register`) — see [Creating an Object](https://github.com/dcqout/dcqinvcore/wiki/Creating-an-Object).

---

## One more mental model: two coordinate spaces

This is the subtle one that bites advanced authors:

- The **background** and most element drawing happen in **image-local** space — `(0,0)` is the
  GUI's top-left, and it sits wherever the screen puts it on your monitor.
- A few things (entity previews, the world-dim gradient) are drawn in **screen** space — raw
  monitor pixels.

dcqinv handles the conversion for you in the built-in widgets. The takeaway: when you set `x`/`y`
on a normal row, you're in image-local space, and that's what you want 99% of the time. If a
custom widget ever looks "offset by the GUI position," it's because it forgot to add the screen
offset — a modder concern, covered in [Creating an Object](https://github.com/dcqout/dcqinvcore/wiki/Creating-an-Object).

---

Next: [Creating a Container](https://github.com/dcqout/dcqinvcore/wiki/Creating-a-Container) — your first hands-on edit.
