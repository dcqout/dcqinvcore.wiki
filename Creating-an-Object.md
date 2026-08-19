# Creating an Object (Java widget) — ⚠️ Advanced / internal

> ⚠️ **Advanced / internal API.** Everything below lives in `src/main/java/dcq/inv/` and **may
> change between mod versions**. The source code is the authoritative contract; this page is
> orientation so you understand the shape of the extension points, not a stability promise. If you
> only came to redecorate screens, you can close this tab — you don't need it.

Sometimes the built-in widgets aren't enough and you want a *new* kind of drawn/interactive element.
Here's how the mod lets you add one.

---

## The contract: `DcqObjectRenderer`

Every drawable element is backed by a class extending `dcq.inv.api.DcqObjectRenderer`. The engine
calls three things:

- **`instantiate(args, textures)`** — given this element's resolved arguments and named textures,
  return an *isolated copy* of the renderer for that one element. This matters because some widgets
  carry per-element state (selected/hover/visible), and each element must not share state with
  another.
- **`render(ctx, g, el, mouseX, mouseY)`** — draw this element for one frame. `ctx` is the
  read-only `DcqScreenContext` (screen size, `left()`/`top()`, `imgWidth()`, `font()`, …); `el` is
  the `DcqElement` (its position, axis, textures, args).
- Optional mouse handlers — `onMouseClicked`, `onMouseDragged`, `onMouseReleased`,
  `onMouseScrolled`. Override the ones your widget needs; return `true` to claim the click so
  vanilla doesn't also handle it.

### Reading arguments
Use the shared readers in `dcq.inv.objects.ObjectArgs` — `strArg`, `intArg`, `floatArg`, `boolArg`,
`axisArg`, `colorArg(a, k, d)`. They're tolerant of missing/wrong-typed values (they fall back to a
default), so your widget won't crash on a typo'd JSON.

### Sharing math
Common helpers (axis-resolved coordinates, image→screen conversion, blit, tooltips) live in
`dcq.inv.api.DcqDraw`. **Important layering rule:** the `api` package must not depend on
layer-C types like `ObjectArgs` — keep shared, vanilla-only helpers in `api`, and call them from
your widget.

---

## Registering it

At mod init, register your renderer with a `dcqinv:<id>`:

- **Simple objects** (like `label`) → `DefaultObjects.register()`.
- **Widgets** (interactive/animated, like `brew`) → `WidgetObjects.register()`.

Then add a matching entry to `objects.json` so the parser knows your argument list:

```json
"dcqinv:my_widget": { "arguments": ["axis", "x", "y", "mode"] }
```

If you skip the `objects.json` entry, the widget is still usable, but its arguments won't be
validated and it won't appear in the dictionary (that's why `anvil_cost`/`creative_title`/
`creative_entity` work without a schema).

---

## Custom conditions — gates you can register

An element row can gate itself with a `conditions` map (see [Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON)).
The built-ins (`tab`, `shulker_color`) are just registered conditions — register your own the
same way:

- Implement `dcq.inv.api.DcqCondition` — two methods: `id()` (the JSON key) and
  `parse(JsonElement args, ...)` → an immutable `ConditionSpec`, or `null` when the args are
  malformed/empty (warn + skip, non-fatal).
- `ConditionSpec.test(ctx, el)` is the per-frame gate — must be side-effect-free and
  allocation-free (it runs every frame for every element).
- Register it at mod init: `ConditionRegistry.register("my_condition", new MyCondition())` —
  exactly how `DefaultConditions` registers the built-ins.

The JSON author surface is identical to the built-ins: `"conditions": { "my_condition": <args> }`.
Follow the uniform convention: a condition that doesn't apply to the current screen **fails**
(returns `false`) — that's why `tab` hides elements off-creative and `shulker_color` hides them
outside a shulker box.

---

## Talking to the screen: capability interfaces

A widget often needs live screen state — "is the beacon powered?", "what's the current scroll
offset?", "which trade is selected?". The mod exposes those through small **capability interfaces**
whose methods are named `dcqinv$…` (the mixin convention). Examples:

- `IStonecutterScrollOwner` — read/write the stonecutter's scroll position.
- `ISmithingPreviewOwner` — read the live armor-stand preview + hovered slot.
- `IRecipeBookOwner` — read/toggle the recipe book.
- `IMerchantButtonOwner`, `IMerchantScrollOwner` — the merchant trinity.
- `IBeaconButtonOwner` — the beacon effect buttons.
- `IShulkerOwner` — the opened shulker box's dye color (feeds the `shulker_color` condition).

In your `render`, cast `ctx` to the interface your screen implements and call its getters. If the
screen doesn't implement it, bail out gracefully (most widgets `no-op` when the menu type doesn't
match — that's why `grindstone_error` does nothing outside a grindstone).

---

## Coordinates: image-local vs screen-local

Remember the two spaces from [Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON):

- Most drawing happens in **image-local** space (inside the `renderSlots` pose translate). Your
  element's `x`/`y` are already there.
- Things that must be in **screen** space — entity previews, the world-dim gradient — need
  `+ctx.left()` / `+ctx.top()` added, because those helpers take raw monitor pixels. The built-in
  widgets (`armor_stand`, `enchanting_book`, `smithing_armor_stand`, `entity_follows_mouse`) all do
  this; copy their pattern so your widget lands in the right place.

---

## Checklist for a new widget

- [ ] Class extends `DcqObjectRenderer`; implements `instantiate` + `render`.
- [ ] Reads args via `ObjectArgs`; shared math via `dcqDraw` (api layer only).
- [ ] Registers at init with a `dcqinv:<id>` (objects vs widgets).
- [ ] Has an `objects.json` schema entry (recommended).
- [ ] Gracefully no-ops when the screen/menu type doesn't match.
- [ ] Uses `ctx.left()/top()` for any screen-local draw.

That's the whole extension surface. The existing widgets in `dcq.inv.widgets` and `dcq.inv.objects`
are the best further reading — they're the reference implementations of every pattern above.