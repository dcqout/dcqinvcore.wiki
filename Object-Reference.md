# Object Reference — the simple building blocks 🧱

Before there were fancy widgets, there were **objects**: the everyday elements every screen is made
of. You've already met most of them — a `label` is an object, a `tooltip` is an object. This page
documents the seven built-in objects so you know exactly what each one does and which arguments it
takes.

(For arranged slots and pictures, see [Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON) — those don't need an
object id; you just point at a texture prefab.)

---

## `label` — a line of text
The workhorse. Use it for titles and section labels.
- **Args:** `text`, `x`, `y`, `color`, `shadow`, `centralized`, `center_x`, `axis`
- `text` — the string to show. The special value `"default"` shows the **screen's own title**
  (so a chest label reads "Chest", etc.). Otherwise write a translation key like
  `"container.inventory"` or literal text.
- `color` — `"#AARRGGBB"` or `"#RRGGBB"` (e.g. `"#FF404040"` is vanilla's dark gray).
- `shadow` — `true`/`false`, draw a shadow behind the text.
- `centralized` — `true` centers the text horizontally over the image width.
- `center_x` — if ≥ 0, centers on this specific image-local x (overrides `centralized`).
- `axis` — anchor (default TOP_LEFT).

```json
{ "id": "label", "text": "default", "x": 29, "y": 6, "color": "#FF404040", "shadow": false }
```

---

## `tooltip` — a hover hint
Shows a tooltip when you hover a rectangle (or a slot).
- **Args:** `slot`, `tip`, `x`, `y`, `w`, `h`, `split`
- `slot` — if given, `x`/`y`/`w`/`h` default to that menu slot's rectangle.
- `tip` — the text/key to show. Special values `"smithing_base"` / `"smithing_add"` pull the
  smithing template descriptions.
- `x`, `y`, `w`, `h` — the hover rectangle (image-local) when `slot` isn't used.
- `split` — wrap width for the tooltip text.

---

## `smelt_animation` — furnace flame & progress
The animated flame + progress arrow on furnaces/smokers/blast furnaces.
- **Args:** `axis`, `lit_x`, `lit_y`, `x`, `y`, `progress_x`, `progress_y`, `lit`, `unlit`, `progress`
- `lit` / `unlit` / `progress` are **prefab names** (not `textures` keys) — they point at
  `textures.json` entries like `smelt_lit`, `smelt_unlit`, `smelt_progress`. The widget looks them
  up by name.
- Three independent anchors: the lit flame at `(lit_x, lit_y)`, the unlit flame at `(x, y)`, the
  progress bar at `(progress_x, progress_y)` (defaults to `(x, y)`).
- Dev pack furnace: unlit `(57,37)`, lit `(56,36)`, progress `(80,34)`.
- No-op on non-furnace menus; each branch draws independently if its prefab is present.

---

## `armor_stand` — armor worn by the player
Renders an armor stand wearing the player's current gear.
- **Args:** `startX`, `startY`, `endX`, `endY`, `size`, `basePlate`, `arms`, `rotation`, `angleX`,
  `angleY`, `tx`, `ty`, `tz`, `axis`
- The `start`/`end` box defines where the stand is drawn (screen-local). Most authors just copy the
  dev pack's numbers.

---

## `entity_follows_mouse` — an entity that looks at the cursor
Draws an entity (the player, the ridden mount, or a spawned type) that turns to follow the mouse —
used for the inventory's player preview and the creative entity box.
- **Args:** `axis`, `startX`, `startY`, `endX`, `endY`, `size`, `back`, `entity`
- `entity` — `"localplayer"`, `"ride"`, `"mount"`, or an entity-type id (spawns a fresh one).
  `"mount"` needs the screen to support mount info.
- `back` — camera distance factor.

---

## `warden_mouse` — alias of `entity_follows_mouse`
There's no special "warden" surface; `warden_mouse` is just an ergonomic alias that resolves to a
fresh `EntityFollowsMouseObject`. Use it exactly like `entity_follows_mouse`.

---

## `raw_texture` — draw one texture (item icon or raw sprite)
Draws a single texture at a position (used, for example, for beacon payment icons).
- **Args:** `texture`, `size`, `x`, `y`
- `texture` — either an **item** id path, e.g. `minecraft:netherite_ingot` (resolved via the item
  registry, not `textures.json`), or a raw **sprite path** containing `/`, e.g.
  `dcqinv:backgrounds/default` (the sprite id `ns:path` maps to
  `assets/ns/textures/gui/sprites/path.png`).
- `size` — optional `[w, h]`. For item icons it scales non-16px icons; for sprite paths it sets the
  draw size, and when omitted the sprite's **native PNG resolution is auto-detected**.
- A container row may also use a path-like id directly — `{ "id": "dcqinv:backgrounds/default" }`
  resolves to this object with the id as the `texture` path.

---

## Recap

| Object | Typical use |
|--------|-------------|
| `label` | titles, section names |
| `tooltip` | hover help |
| `smelt_animation` | furnace/smoker/blast furnace flame + arrow |
| `armor_stand` | player's armor preview |
| `entity_follows_mouse` | player/mount preview that tracks the cursor |
| `warden_mouse` | same as above (alias) |
| `raw_texture` | an item icon or raw GUI sprite |

Next: if you're a modder wanting a *new* kind of object, see
[Creating an Object](https://github.com/dcqout/dcqinvcore/wiki/Creating-an-Object). Otherwise, [Troubleshooting](https://github.com/dcqout/dcqinvcore/wiki/Troubleshooting) is
your friend when something looks off.