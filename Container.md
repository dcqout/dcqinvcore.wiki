### <container_name.json> Usually located at <code>assets/dcqinv/map/containers/<br></code>

Finally the container is created here, you are free to make use of textures and objects, to start, all containers must start with `"container": {}`
and contain `"sizer": "texture_name"` the full container will be the same size as this texture, you can also set the inventory you want to use

### Example 1
```
{ -- Start
 "container": {
   "sizer": "background_base",
   "inventory": { "type": "normal" }
 }
} -- End
```

⚠️ Since the mod only changes the client, not the server, you cannot add more slots than the container or inventory has, for example the crafting table only has 10 slots, you cannot add another one, same with the inventory, the game will likely crash, when making your texture remember that the mod is client side.

Bellow you can see how `"background_base"` takes only `[ {} ]` see that the list/array(`[ ]`) only has one `{ }` inside, that means there is only one `"background_base"` (if you do not specify the position it will default to x 0, y 0, axis 1) as you can see it's called positions not position, because it's a list of `{"X":0,"Y":0,"axis":1}` like shown in example 3. Every slot must have `"type": "slot"`. That's the basics.

### Example 2
```
{ -- Start
 "background_base": [ { } ],
 "player_bg": [ 
   {"positions": [ {"X": 25, "Y": 7} ]} 
 ]
} -- End
```

### Example 3
```
{ -- Start
 "slot": [ { 
   "type": "slot",
   "texture_offset": {"X": -1, "Y": -1},
   "positions": [ {"X": 56, "Y": 17}, {"X": 56, "Y": 53} ]
 } ]
} -- End
```

### Condition, Conditional, Callback

Condition runs only one time before container creation, Conditional runs before every draw call, Callback runs after every draw call. they must have a name and may contain arguments, those arguments may only appear here, different from objects.

```
{ -- Start
 "recipe_book": [ {
   "conditional": {
      "name": "recipe_book",
      "arguments": { "sizer": "recipe_book_screen", "gap": 4, "book_gap": -1 }
   },
   "positions": [ {"X": 20, "Y": 34} ]
 } ]
} -- End
```