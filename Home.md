# Welcome to the dcqinv Wiki 👋

**dcqinv** (Wiki has been AI translated/enhanced by `Tama🤖`) lets you redesign Minecraft's container and inventory screens — the crafting table,
chest, anvil, smithing table, creative inventory, and more — using plain **JSON files inside a
resource pack**. No hardcoded layouts, no recompiling the mod to move a slot. If you can edit a
text file, you can restyle a GUI.

This Wiki is written for two kinds of people:

- **Authors** — you want to change how screens *look* by writing JSON. You never open Java.
 Start at [Pack Structure](https://github.com/dcqout/dcqinvcore/wiki/Pack-Structure) and work down the list.
- **Developers** — you're making a mod and want to add a *brand-new* screen or a *brand-new*
 widget. Those pages are clearly marked **Advanced / internal**; skip them if you only came to
 redecorate.

> 💡 **The one thing to remember:** dcqinv is *opt-in*. If there is no `containers/<key>.json`
> for a particular screen, that screen keeps rendering exactly like vanilla. Nothing breaks — it
> just stays default. So you can safely tinker with one screen and leave the others alone.

---

## How the docs are organized

Think of it as a staircase. The bottom steps are the files you edit; the top steps are the
reference you come back to when you forget an argument.

| Page | What it's for |
|------|---------------|
| [Pack Structure](https://github.com/dcqout/dcqinvcore/wiki/Pack-Structure) | Where the files go, namespaces, how reload works. Read this first. |
| [Textures JSON](https://github.com/dcqout/dcqinvcore/wiki/Textures-JSON) | Defining the pictures (prefabs) your screens draw. |
| [Objects JSON](https://github.com/dcqout/dcqinvcore/wiki/Objects-JSON) | The argument list for each built-in widget. Usually you just copy it. |
| [Templates](https://github.com/dcqout/dcqinvcore/wiki/Templates) | Reusable chunks of elements (like the player's inventory). |
| [Containers JSON](https://github.com/dcqout/dcqinvcore/wiki/Containers-JSON) | **The big one** — the full language for describing a screen. |
| [Creating a Container](https://github.com/dcqout/dcqinvcore/wiki/Creating-a-Container) | A friendly, step-by-step first edit (author + modder halves). |
| [Widget Reference](https://github.com/dcqout/dcqinvcore/wiki/Widget-Reference) | Every widget, what it does, and its arguments. |
| [Object Reference](https://github.com/dcqout/dcqinvcore/wiki/Object-Reference) | The seven simple objects (`label`, `tooltip`, …). |
| [Creating an Object](https://github.com/dcqout/dcqinvcore/wiki/Creating-an-Object) | **Advanced** — writing your own Java widget. |
| [Troubleshooting](https://github.com/dcqout/dcqinvcore/wiki/Troubleshooting) | It looks vanilla / I got a warning — fixes. |

---

## The 30-second mental model

Every screen is described by **one JSON file** named after the screen's *key*:

```
assets/dcqinv/map/containers/crafting_table.json → the crafting table
assets/dcqinv/map/containers/anvil.json → the anvil
assets/dcqinv/map/containers/single_chest.json → a small chest
```

Inside that file you list **elements** — slots, labels, pictures, and little animated widgets —
and dcqinv draws them instead of vanilla. The pictures those elements use are *defined* in
`textures.json`, and the *arguments* each widget understands are listed in `objects.json`.

That's the whole loop. The rest of the Wiki just fills in the details so you can do it confidently.

---

## Where do I actually start?

**If you just want to redecorate:** grab the **example resource pack** (a ready-made
`assets/dcqinv/map/` with working layouts for every vanilla screen), copy its `assets/dcqinv/map`
folder into your own resource pack, and edit whichever `containers/*.json` you like. Then press
**F3+T** in game to reload. [Pack Structure](https://github.com/dcqout/dcqinvcore/wiki/Pack-Structure) explains the folder.

> 📦 **Example resource pack download:** _https://modrinth.com/resourcepack/vanilla-defaults_

**If you're building a mod:** read [Creating a Container](https://github.com/dcqout/dcqinvcore/wiki/Creating-a-Container) (the modder
half) and, if you need a custom widget, [Creating an Object](https://github.com/dcqout/dcqinvcore/wiki/Creating-an-Object).

Happy editing — and remember, worst case you delete a file and the screen goes back to normal. 🎨