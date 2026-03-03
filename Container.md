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

### Example 2
```
{ -- Start
 "background_base": [ { } ],
 "player_bg": [ 
   {"positions": [ {"X": 25, "Y": 7} ]} 
 ]
} -- End
```