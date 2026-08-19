# Widget Reference — every built-in widget 🧰

A **widget** is a first-class, usually *animated or interactive* element: a brewing progress bar, a
scrollable recipe list, the anvil's rename field, the creative inventory's tab bar, and so on.
Plain slots and labels aren't "widgets" — those are in [Object Reference](https://github.com/dcqout/dcqinvcore/wiki/Object-Reference) and
[Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON).

Each widget below lists: what it draws, which screen it belongs to, when it *does nothing* (its
gate), the arguments it understands, and any named `textures` it expects. Argument tables come
straight from the mod's `objects.json`; copy the dev-pack JSON for real coordinates rather than
hand-typing the long geometry lists.

> 📌 **Three widgets are registered in code without an `objects.json` schema entry** — `anvil_cost`,
> `creative_title`, `creative_entity`. You can still *use* them (just write `"id": "anvil_cost"` etc.);
> they simply aren't listed in the dictionary file. Their arguments are noted below.

> 🖱️ **Clickable widgets** are marked with a 🖱️. These respond to mouse clicks; place them where
> the vanilla control used to be, or wherever you want the new button.

---

## Brewing, smelting & furnaces

### `brew` — brewing stand animation
Draws the fuel bar, brew-progress arrow, and rising bubbles on the brewing stand. Three independent
anchors; each branch is skipped if its texture is missing.
- **Screen:** `brewing_stand`
- **Args:** `axis`, `fuel_x`, `fuel_y`, `progress_x`, `progress_y`, `bubbles_x`, `bubbles_y`, `x`, `y`
- **Textures:** `fuel`, `progress`, `bubbles` (all required for their branch)
- Dev pack positions: fuel `(60,44)`, progress `(97,16)`, bubbles `(63,14)`.

### `crafter_redstone` — crafter powered indicator
Shows the powered/unpowered sprite based on `menu.isPowered()`.
- **Screen:** `crafter`
- **Args:** `axis`, `x`, `y`
- **Textures:** `powered` / `unpowered` — if the matching texture is missing the indicator simply
  isn't drawn (there's no vanilla fallback).

### `crafter_slot` — crafter 3×3 slot grid
A slot that draws a disabled overlay when the menu slot is turned off, and changes the cursor.
- **Screen:** `crafter`
- **Args:** `axis`, `x`, `y`, `slot_index`
- **Textures:** `enabled`, `disabled`
- Note: like any slot, binding is auto-counter-first — omit `slot_index` to take the next counter
  slot, or set it to force a specific menu slot (see Containers JSON, slot binding math).

---

## Error / status overlays

These draw a small "✕" or warning when something's wrong. They're **gate-controlled** — if the
condition isn't met, they draw nothing (so they're safe to leave in).

### `grindstone_error` 🖱️-ish (hover tooltip)
Draws the error sprite when an input exists but there's no result.
- **Screen:** `grindstone` · **Args:** `axis`, `x`, `y` · **Textures:** `error`

### `smithing_error`
Like grindstone, for the smithing table's result slot.
- **Screen:** `smithing` · **Args:** `axis`, `x`, `y` · **Textures:** `error` (dev pack: `result_arrow_error`)

### `cartography_error`
The cartography-table invalid-recipe overlay (locked-map-with-paper, etc.). Separate from
`cartography_map` on purpose.
- **Screen:** `cartography_table` · **Args:** `axis`, `x`, `y` · **Textures:** `error`

### `cartography_map`
Draws the live map preview — vanilla's `renderResultingMap` port: the map frame sprite plus the
scaled map content, with the paper / glass-pane "duplicate" and "locked" variants.
- **Screen:** `cartography_table` · **Args:** `axis`, `x`, `y`, `variant`
  (`textures` is declared in the schema but not read — the refs come from the row's `textures:` block)
- **Textures:** `map`, `scaled_map`, `duplicated_map`, `locked`
- `variant` pins a branch: `scaled_map` / `duplicated_map` / `locked` / `map`. Omitted → auto-picks
  from the input slots, byte-faithful to vanilla; an unknown pinned variant falls back to the plain
  `map` branch. The invalid-recipe ✕ is the separate `cartography_error` widget.

### `anvil_error`
The anvil's "no result" ✕ overlay.
- **Screen:** `anvil` · **Args:** `axis`, `x`, `y` · **Textures:** `error`

### `anvil_cost` (code-only)
The cost line ("X levels" or "Too Expensive!"). Right-edge aligned text + background fill; no
sprite.
- **Screen:** `anvil` · **Args:** `axis`, `x` (right inset), `y`, `height`

---

## Scrollable lists

These are the big interactive widgets (recipe choosers, trade lists). They read live screen state
and handle their own click/drag/scroll. **Copy the dev-pack geometry** — the arg lists are long and
the defaults are tuned to vanilla positions.

### `stonecutter_list` 🖱️
The 4×3 recipe grid + scroller.
- **Screen:** `stonecutter` · **Args:** `axis`, `x`, `y`, `grid_x`, `grid_y`, `cell_w`, `cell_h`,
  `cols`, `rows`, `step_x`, `step_y`, `scroller_x`, `scroller_full_h`, `scroller_w`, `scroller_h`,
  `scroll_track_top`
- **Textures:** `scroller`, `scroller_disabled`, `slot_bg`, `slot_bg_selected`, `slot_bg_hover`

### `loom_list` 🖱️
The 4×4 pattern grid + scroller + banner preview.
- **Screen:** `loom` · adds `thumb_w`, `thumb_h`, `preview_x`, `preview_y`, `preview_size` to the
  stonecutter arg set.
- **Textures:** `scroller`, `scroller_disabled`, `pattern`, `pattern_selected`, `pattern_highlighted`,
  plus `banner`/`flag` preview handled by the screen.

### `merchant_list` 🖱️
The 7-row trade list + scroller + XP bar.
- **Screen:** `merchant` · **Args:** `axis`, `x`, `y`, `visible_rows`, `row_x`, `row_top`,
  `row_y_stride`, `cost_a_x`, `cost_b_x`, `result_x`, `arrow_x`, `arrow_y`, `out_of_stock_x`,
  `out_of_stock_y`, `scroller_x`, `scroller_track_top`, `scroller_track_h`, `scroller_w`,
  `scroller_h`, `progress_x`, `progress_y`, `progress_w`, `progress_h`
- **Textures:** `scroller`, `scroller_disabled`, `out_of_stock`, `trade_arrow`,
  `trade_arrow_out_of_stock`, `discount_strikethrough`, `xp_bar_background`, `xp_bar_current`,
  `xp_bar_result`
- The per-row **trade buttons** are a *separate* widget — see `merchant_trade_button`.

### `merchant_trade_button` 🖱️
One button per trade row (7 in the dev pack). Carries per-row state (selected/hover/visible) and a
hover tooltip.
- **Screen:** `merchant` · **Args:** `axis`, `x`, `y`, `index`, `w`, `h`, `variant`
- **Textures:** `button`, `button_selected`, `button_highlighted`, `button_disabled`

---

## Anvil & smithing specifics

### `anvil_text` 🖱️
Draws BOTH the rename-field sprite AND the live typing box (the box is owned by the mod; this widget
paints sprite-under, text-on-top).
- **Screen:** `anvil` · **Args:** `axis`, `x`, `y`, `box_x`, `box_y`
- **Textures:** `text` (enabled sprite), `text_disabled`
- `x`/`y` position the *sprite*; `box_x`/`box_y` independently position the *typing rectangle*
  (they default to the sprite + vanilla's `+3/+4` inset).

### `smithing_armor_stand`
The little armor-stand preview in the smithing table.
- **Screen:** `smithing` · **Args:** `axis`, `x`, `y`, `size` (default `[40,60]`)

### `smithing_tooltip`
Mode-driven hover tooltips (the four vanilla smithing onboarding flavors). Each mode has its own
hover region.
- **Screen:** `smithing` · **Args:** `mode` (`error` / `missing_template` / `base_description` /
  `addition_description`), `slot` (0/1/2 for the description modes), `hover` (`[x,y,w,h]` for `error`)
- Dev pack uses four separate rows, one per mode.

---

## Beacon

### `beacon_effect_button` 🖱️
The stateful effect-selection buttons (power / upgrade / confirm / cancel) — one `variant` per row.
- **Screen:** `beacon` · **Args:** `axis`, `x`, `y`, `variant`, `tier`, `effect`, `w`, `h`
- **Textures:** `button`, `button_selected`, `button_highlighted`, `button_disabled`, `icon`
- `variant` picks the behavior: `power`, `upgrade`, `confirm`, `cancel`. `effect` is a mob-effect id
  (e.g. `minecraft:speed`).

---

## Enchanting

### `enchanting_levels`
One row of the three-row enchant list. Use three rows with `row: 0/1/2`.
- **Screen:** `enchantment` · **Args:** `axis`, `x`, `y`, `row` · **Textures:** `slot`,
  `slot_highlighted`, `slot_disabled`, `level_icon_on`, `level_icon_off`

### `enchanting_book`
The floating spell-book model.
- **Screen:** `enchantment` · **Args:** `axis`, `x`, `y`

---

## Recipe book

### `recipe_book_button` 🖱️
The toggle button. The mod owns both its paint and its click (vanilla's button is cancelled).
- **Screens:** any recipe-book screen (crafting, furnace, etc.) · **Args:** `axis`, `x`, `y`, `w`, `h`
- **Textures:** `button`, `button_highlighted` (fall back to vanilla `recipe_book/button` if absent)

---

## Survival inventory extras

### `effects_inventory`
The status-effects list on the side of the survival inventory (replaces vanilla's native draw).
- **Screen:** `player_inventory` · **Args:** `axis`, `x`, `y` (default: just right of the panel)
- Auto-hides when there's no room (e.g. recipe book open) — geometry-driven, no flag needed.

---

## Creative inventory (all code-only schema except where noted)

These together rebuild the creative screen. Order/positions matter; copy `creative_inventory.json`.

### `creative_title`
The screen title. · **Args:** `axis`, `x`, `y` (code-only schema)

### `creative_search_box`
A background sprite under vanilla's search box (vanilla still owns the box). · **Args:** `axis`, `x`, `y`, `w`, `h`
- Drawn only on the Search tab.

### `creative_item_grid`
The active tab's items in a scrollable cell window. · **Args:** `axis`, `x`, `y`, `cols`, `rows`, `cell`
- **Textures:** `slot` (static frame drawn under every cell — optional, vanilla's grid has none),
  `empty` (under an empty cell), `highlight` (under the hovered cell's item)

### `creative_scrollbar` 🖱️
The draggable + wheel-scroll thumb. · **Args:** `axis`, `x`, `y`, `w`, `h`, `thumb_h`
- **Textures:** `track`, `thumb`, `thumb_disabled`

### `creative_tab` 🖱️
One tab button per `CreativeModeTabs.tabs()` entry — use one row per tab, indexed `0…13`.
- **Args:** `axis`, `x`, `y`, `w`, `h`, `index`
- **Textures:** `selected`, `unselected`

### `creative_entity`
The entity preview on the creative screen. · **Args:** none (code-only schema)

---

## Quick "which widget, which screen?" index

| Widget | Screen(s) |
|--------|-----------|
| `brew` | brewing_stand |
| `crafter_redstone`, `crafter_slot` | crafter |
| `grindstone_error` | grindstone |
| `smithing_error`, `smithing_armor_stand`, `smithing_tooltip` | smithing |
| `cartography_error`, `cartography_map` | cartography_table |
| `anvil_text`, `anvil_cost`, `anvil_error` | anvil |
| `stonecutter_list` | stonecutter |
| `loom_list` | loom |
| `merchant_list`, `merchant_trade_button` | merchant |
| `beacon_effect_button` | beacon |
| `enchanting_levels`, `enchanting_book` | enchantment |
| `recipe_book_button` | crafting_table, furnace, smoker, blast_furnace, … |
| `effects_inventory` | player_inventory |
| `creative_title`, `creative_search_box`, `creative_item_grid`, `creative_scrollbar`, `creative_tab`, `creative_entity` | creative_inventory |

Next: [Object Reference](https://github.com/dcqout/dcqinvcore/wiki/Object-Reference) — the simpler building blocks (`label`, `tooltip`, …).
