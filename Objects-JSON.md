# Objects JSON — the widget argument lists 📋

`objects.json` is the **dictionary** of every built-in widget: for each one, it lists the
*arguments* that widget understands. In normal authoring you **copy this file and never touch
it**. This page explains what it is, why it exists, and the one rule that matters.

---

## What it actually is

A flat object. Each key is a widget id (always in the `dcqinv:` namespace), and each value is the
list of argument names that widget accepts:

```json
{
  "dcqinv:label":           { "arguments": ["text", "x", "y", "color", "shadow", "centralized", "center_x", "axis"] },
  "dcqinv:smelt_animation": { "arguments": ["axis", "lit_x", "lit_y", "x", "y", "progress_x", "progress_y", "lit", "unlit", "progress"] },
  "dcqinv:brew":            { "arguments": ["axis", "fuel_x", "fuel_y", "progress_x", "progress_y", "bubbles_x", "bubbles_y", "x", "y", "textures"] }
}
```

That's the *whole* file. No pictures, no coordinates — just "this widget takes these knobs."

> 📍 In the mod's source this lives at `src/main/resources/assets/dcqinv/map/objects.json`. The dev
> test pack does **not** ship its own copy — it inherits the mod's. So when you make your own pack,
> copy `objects.json` from the mod source (or just don't include one and use the defaults).

---

## The one rule that matters

> **The id in `objects.json` is a Java class.** You cannot invent a new widget here.

If you write an id that has no matching Java class registered by the mod, dcqinv logs a warning and
**drops** that entry. The JSON is a *description* of existing code, not a way to create code.

So:

- ✅ Copy `objects.json` as-is. Safe.
- ✅ Use the ids it lists as `id:` values in your container files. Safe.
- ❌ Add a brand-new `"dcqinv:my_cool_thing"` hoping it becomes a widget. It won't.
- ⚠️ Edit an existing widget's `arguments` list. This *can* desync from the Java class and break
  that widget. Only do it if you know what you're doing.

---

## Which widgets are listed?

Almost all of them. The mod registers 7 simple **objects** and 27 **widgets**; `objects.json`
describes 31 of those 34 (the three exceptions — `anvil_cost`, `creative_title`,
`creative_entity` — are wired in code and need no schema entry; you can still *use* them, you just
won't see them listed).

You don't need to memorize the argument lists — that's what
[Widget Reference](https://github.com/dcqout/dcqinvcore/wiki/Widget-Reference) and [Object Reference](https://github.com/dcqout/dcqinvcore/wiki/Object-Reference) are for.
Think of `objects.json` as the machine-readable version of those two pages.

---

## Why does this file even exist, then?

Two reasons:

1. **Validation.** When you write `"id": "brew"` with a bad argument name, dcqinv checks it against
   this list and warns you, instead of silently ignoring the mistake.
2. **Future-proofing.** If a mod update changes a widget's arguments, the shipped `objects.json`
   reflects it, so your editor/tooling can keep up.

For day-to-day redecorating, treat it as read-only. 👍

Next: [Templates](https://github.com/dcqout/dcqinvcore/wiki/Templates) — reusable chunks of elements.
