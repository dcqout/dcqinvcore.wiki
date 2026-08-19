# Textures JSON — your picture library 🖼️

Every element on a screen draws *something*. That something is a **texture** — a sprite defined
once in `textures.json` and then referenced by name everywhere else. This page shows you how to
declare those pictures. You'll rarely need more than copy-paste from the dev pack.

Think of `textures.json` as a **catalog**: *"here is a picture called `standard_slot`, it lives
at this sprite, it's 18×18, and it's a slot."* Your container files later say *"draw `standard_slot`
here"* — they never mention the sprite directly.

---

## The shape of the file

It's a flat object: each key is a **prefab name** you invent, and each value describes one
picture (or a group of pictures).

```json
{
  "standard_slot": { "identifier": "dcqinv:slot", "size": [18, 18], "type": "slot" },
  "background":    { "identifier": "dcqinv:background", "size": [176, 166] },
  "bg_short":      "dcqinv:background",
  "furnace_sprites": {
    "pool": [
      { "name": "lit", "identifier": "dcqinv:furnace_lit", "size": [14, 14] },
      { "name": "progress", "identifier": "dcqinv:furnace_progress", "size": [22, 16] }
    ]
  }
}
```

### Single prefab
- **Shortcut:** a plain texture prefab needs no object at all — a bare string IS the
  `identifier`: `"bg_short": "dcqinv:background"`. `type` defaults to `"texture"` and the size is
  read from the PNG automatically. Use the full object form when you need `"type": "slot"`, a
  size that differs from the PNG, or a `pool`.
- `identifier` — the sprite to draw (a normal Minecraft atlas id). Bare names like `slot` become
  `dcqinv:slot`; write the full `minecraft:…` when you mean a vanilla sprite.
- `size` — `[width, height]` in pixels. **This must be a two-number array** `[18, 18]`. Writing
  `{ "X": 18, "Y": 18 }` is rejected.
- `type` — optional. `"slot"` (the picture is a slot frame) or `"texture"` (the default). Mostly
  you only need `"slot"` for slot backgrounds.

### Pool prefab
Some widgets need several related sprites (a furnace has a lit flame, an unlit flame, a progress
bar). Group them under `"pool"`, giving each a `name`. Later, a row references them by that name:
`"textures": { "lit": "furnace_sprites", "progress": "furnace_sprites" }` and the widget picks the
right sub-sprite by `name`. In practice the dev pack keeps each sprite as its *own* prefab (e.g.
`smelt_lit`, `smelt_progress`) and you reference those directly — both styles work.

---

## Two little rules that save headaches

1. **Bare ids get the `dcqinv:` namespace.** `identifier: "slot"` means `dcqinv:slot`. To point at
   a vanilla sprite, write the full `minecraft:container/slot/boots` form.
2. **`size` is `[w, h]`, never an object.** If you see a warning about `size`, this is why.

---

## How elements actually use a prefab

An element row points at a prefab by its **key**, not its identifier:

```json
{ "id": "background" }  ← draws the "background" prefab (a plain texture)
{ "id": "standard_slot", "type": "slot" }  ← draws the "standard_slot" prefab as a slot
```

Some widgets go further and read *named* sub-textures from the row's `"textures"` block. The rule
there: `"textures": { "alias": "prefabName" }` looks up `prefabName` in this catalog, takes its
main picture, and hands it to the widget under `alias`. The widget then reads
`element.getTexture("alias", 0, 0)`. You'll see this with brewing stands, beacons, merchants, etc.

Example from the dev pack (`brewing_stand.json`):

```json
{
  "id": "brew",
  "textures": {
    "fuel": "brewing_fuel",
    "progress": "brewing_progress",
    "bubbles": "brewing_bubbles"
  }
}
```

The `brew` widget receives three resolved pictures keyed `fuel` / `progress` / `bubbles`.

---

## Common warnings (and what they mean)

| Warning | Cause | Fix |
|---------|-------|-----|
| `background 'x' not found` | a container row asks for a prefab `x` that isn't in `textures.json` | add the prefab, or fix the spelling/namespace |
| bad `size` shape | you wrote `{X,Y}` instead of `[w,h]` | use the array form |
| prefab `x` not found (from a `textures` block) | the alias points at a missing prefab name | check the prefab name in `textures.json` |

---

## Quick checklist

- [ ] Each picture you use is declared in `textures.json`.
- [ ] `size` is `[w, h]`.
- [ ] Slot frames say `"type": "slot"` (plain textures may be a bare string).
- [ ] Vanilla sprites use the full `minecraft:…` name.

Next: [Objects JSON](https://github.com/dcqout/dcqinvcore/wiki/Objects-JSON) — the argument lists, which you usually just copy.
