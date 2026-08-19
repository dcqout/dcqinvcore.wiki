# Templates — reusable element chunks ♻️

Most screens share a boring-but-important piece: the player's own inventory (the 3×9 grid plus the
hotbar) at the bottom. Typing that out in every container file would be tedious and error-prone.
**Templates** solve that: define a block of elements once, reuse it everywhere with one line.

A template is just a **list of element rows** — the exact same rows you'd write inside a
container's `elements` array.

---

## Defining a template

In `templates/player_full_inventory.json` (straight from the dev pack):

```json
[
  {
    "id": "standard_slot",
    "pattern": ["#########", "#########", "#########"],
    "start": [8, 84],
    "offset": [-1, -1],
    "spacing": 18
  },
  {
    "id": "standard_slot",
    "pattern": ["#########"],
    "start": [8, 142],
    "offset": [-1, -1],
    "spacing": 18
  }
]
```

That's the 27-slot survival inventory (3 rows of 9) plus the 9-slot hotbar, expressed as two
pattern grids. (Patterns are explained in [Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON) — don't worry about
the details yet.)

---

## Using a template

In any container file, drop a single include row into a layer:

```json
"post_elements": [
  { "id": "label", "text": "container.inventory", "x": 8, "y": 72, "color": "#FF404040" },
  { "template": "player_full_inventory" }
]
```

The `{ "template": "player_full_inventory" }` row expands **in place** — as if you'd pasted the
template's rows right there. Almost every container in the dev pack ends with exactly this.

---

## Re-anchoring a template (shifting it)

Sometimes the shared inventory needs to sit at a different height on a taller screen (a 6-row
double chest, say). Instead of editing the template, **shift it** where you include it:

```json
{ "template": "player_full_inventory", "offset": [0, 18] }
```

`offset` (or a bare `x` / `y` on the include) is added to every child element's position. So the
whole inventory moves down 18 pixels without touching the template itself. This is how the
chest-family JSONs reuse one template at different heights.

> 🔎 **A subtlety worth knowing:** this `offset` shifts the *element* positions. It is **not** the
> per-slot `offset: [-1, -1]` you'll see on individual slot rows — that one nudges only the slot's
> *picture*, not the item. Two different "offset" concepts; the template one moves the block, the
> slot one fine-tunes the sprite.

---

## Nesting & cycles

A template may include another template. dcqinv detects accidental cycles (a template that includes
itself, directly or indirectly) and logs a warning instead of looping forever. Just don't do that.

---

## When to make your own template

Make one when you find yourself copying the **same group of elements** into three or more
containers — a custom status panel, a decorative border, a row of buttons. Define it once in
`templates/`, then `{ "template": "my_thing" }` everywhere.

Next: [Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON) — the full language for a screen.
