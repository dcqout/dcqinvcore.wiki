# Creating a Container — your first edit ✏️

Time to actually do it. This page has two halves:

- **[For authors](#for-authors-json-only)** — redecorate a screen by editing JSON. This is the
  common path; you don't need Java.
- **[For modders](#for-modders-a-new-screen-key--advanced--internal)** — make dcqinv recognize a
  *brand-new* screen that vanilla (or your mod) added. Requires editing the mod's Java.

---

## For authors (JSON only)

### Step 1 — Get a pack to edit
Copy the example resource pack's `map` folder (download link in [Home](https://github.com/dcqout/dcqinvcore/wiki/Home)) into your own resource pack:

```
<example_pack>/assets/dcqinv/map/   →   <your_pack>/assets/dcqinv/map/
```

You now have working `textures.json`, `objects.json` (inherited), `templates/`, and a full
`containers/` folder. Edit freely — your pack overrides the mod's defaults for any screen you
touch.

### Step 2 — Pick the screen you want
Each file in `containers/` is one screen. The valid keys are:

```
anvil            beacon           blast_furnace     brewing_stand
cartography_table crafter         crafting_table    creative_inventory
dispenser        double_chest     double_copper_chest ender_chest
barrel           single_chest     single_copper_chest enchantment
furnace          grindstone       hopper            horse_0 … horse_5
loom             merchant         nautilus          player_inventory
shulker_box      smithing         smoker            stonecutter
```

(The `horse_0`…`horse_5` ones cover the mount/llama family by chest-column count; `creative_inventory`
and `player_inventory` are the two survival/creative player screens.)

Open the one you want. Let's use `crafting_table.json`.

### Step 3 — Change something small
Here's the dev pack's crafting table, trimmed to the interesting bits:

```json
{
  "container": { "size": [176, 166], "background": "background", "screen_overlay": true },
  "pre_elements": [
    { "id": "background" },
    { "id": "result_arrow_big", "x": 90, "y": 35 }
  ],
  "elements": [
    { "id": "label", "text": "default", "x": 29, "y": 6, "color": "#FF404040", "shadow": false },
    { "id": "big_slot", "type": "slot", "slot_index": 0, "offset": [-5, -5], "x": 124, "y": 35 },
    { "id": "standard_slot", "type": "slot", "offset": [-1, -1],
      "pattern": ["###", "###", "###"], "start": [30, 17], "spacing": 18 }
  ],
  "post_elements": [
    { "id": "label", "text": "container.inventory", "x": 8, "y": 72, "color": "#FF404040" },
    { "template": "player_full_inventory" }
  ]
}
```

Let's make two safe changes:

1. **Recolor the background.** Swap the background prefab for one you define in `textures.json`
   (say `my_crafting_bg`), and set its `size` to match your PNG. Or just change `size` if you
   resized the existing one.
2. **Move the output slot.** The result slot is the `big_slot` with `slot_index: 0` at `(124, 35)`.
   Change `x`/`y` to move it — e.g. `"x": 110, "y": 30`. The item inside follows automatically
   because the slot *is* that position; only the picture is nudged by `offset`.

Save, then press **F3+T** in game. The crafting table now reflects your edits.

> 🧪 **Minimal first experiment:** just change the label's `"text"` from `"default"` to
> `"Hello!"` and reload. If the title changes, your pack is loading correctly — then undo it.

### Step 4 — What you *can't* do as an author
You can only **override existing keys**. You cannot invent a new screen key from JSON (that needs
Java — see below). And you cannot create new widgets from JSON (see
[Objects JSON](https://github.com/dcqout/dcqinvcore/wiki/Objects-JSON)). Everything else — positions, sizes, colors, overlays, which
widgets appear, the player-inventory template — is yours to shape.

---

## For modders: a new screen key — ⚠️ Advanced / internal

> ⚠️ **Advanced / internal API.** The Java surface below may change between mod versions. The
> source in `src/main/java/dcq/inv/` is the authority; treat this as orientation, not a promise.

dcqinv decides "is there a layout for this screen?" through `MenuTypeRegistry.keyFor(menu)`. To
make a *new* screen addressable by a `containers/<key>.json` file, that method must return a key
for your menu. How you do that depends on the menu's shape:

- **Fixed-shape menus** (one class = one screen) are listed in `MenuTypeRegistry`'s static `KEYS`
  map, e.g. `put(CraftingMenu.class, "minecraft:crafting_table")`. Add your menu class + key there.
- **Shape-varying menus** can't use a static map because one class serves many screens. The two
  built-in examples are the chest family (`ChestMenu`) and the mount family (`AbstractMountInventoryMenu`),
  which `keyFor` dispatches at runtime by the clicked block / chest-column count. Mirror that
  pattern: read whatever identifies your variant and return the right `minecraft:<key>`.

Once `keyFor` returns your key, a `containers/<key>.json` (authored by anyone) takes over that
screen. You do **not** need to write the layout in Java — that's the whole point.

If your screen also needs *custom drawn behavior* (not just rearranged vanilla slots), you'll
likely need a widget too — see [Creating an Object](https://github.com/dcqout/dcqinvcore/wiki/Creating-an-Object).

---

Next: [Widget Reference](https://github.com/dcqout/dcqinvcore/wiki/Widget-Reference) — what every widget does and the arguments it takes.
