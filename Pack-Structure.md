# Pack Structure & How It Loads 📁

Before you write a single element, you need to know *where* the files live and *how* the mod
finds them. This page is short on purpose — get this right once and every other page makes sense.

---

## The folder layout

A dcqinv resource pack is just a normal Minecraft resource pack with one special folder:

```
my_pack/
├── pack.mcmeta
└── assets/
 └── dcqinv/ ← the namespace (dcqinv)
 └── map/ ← everything dcqinv reads lives here
 ├── textures.json ← the pictures (prefabs)
 ├── objects.json ← argument lists for widgets (copy, rarely edit)
 ├── templates/ ← reusable element chunks
 │ └── player_full_inventory.json
 └── containers/ ← ONE file per screen
 ├── crafting_table.json
 ├── anvil.json
 ├── single_chest.json
 └── … (one per screen key)
```

That's it. There is **no** `containers.json` or `inventory.json` index file — older versions of
this mod had one, but today each screen is its own file and the mod *discovers* them
automatically.

> 📦 **Don't have a pack yet?** Copy the **example resource pack** (shipped separately from the
> mod — see the download link at the top of [Home](https://github.com/dcqout/dcqinvcore/wiki/Home). Its `assets/dcqinv/map/` contains
> working examples for every vanilla screen and is the safest starting point.

---

## Namespaces & how a file becomes a screen

The folder name under `assets/` is the **namespace**. The mod's own files use `dcqinv`, and that's
what you'll almost always use too.

A container file's **name** decides which screen it controls:

```
containers/crafting_table.json → key minecraft:crafting_table
containers/anvil.json → key minecraft:anvil
containers/single_chest.json → key minecraft:single_chest
```

Two things to notice:

1. The **file's namespace is ignored.** Every vanilla screen resolves under `minecraft:`, so
 `containers/crafting_table.json` always means `minecraft:crafting_table` no matter which
 namespace folder it sits in. (Cross-namespace references *inside* JSON — like pointing at
 `minecraft:container/slot/boots` — do keep their full name.)
2. The **key must match a screen the mod knows about.** The full list of valid keys is in
 [Creating a Container](https://github.com/dcqout/dcqinvcore/wiki/Creating-a-Container). If you make up a name, nothing happens — the
 mod simply never looks for it.

---

## How files stack (merge vs. replace)

Resource packs load in a stack (your enabled packs, top to bottom). dcqinv treats the five file
kinds differently — this matters when two packs both try to change the same thing:

| File kind | Strategy | What it means |
|-----------|----------|---------------|
| `textures.json` | **merge, last-wins** | Two packs can each add prefabs; a prefab defined in both uses the higher pack's version. |
| `objects.json` | **merge, last-wins** | Argument schemas combine the same way. |
| `templates/*.json` | **merge, last-wins** | A template of the same name uses the top pack's version. |
| `containers/<key>.json` | **highest-priority only** | A whole screen layout is one coherent thing, so the *top* pack's file wins entirely. Lower packs are ignored for that screen. |

So: you can gently *add* textures from a second pack, but you **replace** a screen wholesale.

---

## The on/off switch

Here's the mental model that prevents 90% of confusion:

> When a screen opens, dcqinv asks: *is there a `containers/<key>.json` for this screen?*
> - **Yes** → it draws your layout instead of vanilla.
> - **No** → it does nothing and the screen looks exactly like vanilla.

That's why deleting a container file is always safe, and why a fresh pack only changes the
screens you explicitly describe.

---

## Reloading your changes

You don't need to restart the game:

- Press **F3+T** to reload all resource packs (this re-runs dcqinv's loader too).
- Or close and reopen the world / re-enable the pack.

When it reloads, dcqinv reads the files in this order: **textures → objects → templates →
containers**. Each file is parsed on its own, so if one file has a typo, the others still load
and you just get a warning in the log for the broken one. See
[Troubleshooting](https://github.com/dcqout/dcqinvcore/wiki/Troubleshooting) for reading those warnings.

---

## Where the PNGs go

The `identifier` in `textures.json` points at a normal Minecraft **sprite** (an atlas texture),
exactly like vanilla GUIs use. In the dev pack those live under
`assets/dcqinv/textures/gui/sprites/…`. If you add your own pictures, drop the PNGs wherever your
atlas expects them and reference them by their sprite identifier.

Next: [Textures JSON](https://github.com/dcqout/dcqinvcore/wiki/Textures-JSON) — defining those pictures.