### <textures.json> Located at <code>assets/dcqinv/map/<br></code>

Here is where you define your sprites texture location, you must place your sprites inside <code>assets\minecraft\textures\gui\sprites\dcqinv<br></code> or some other folder like <code>assets\minecraft\textures\gui\sprites\fletching</code>

You can define your textures by naming it, giving the location named identifier, and the pixels size <br>

like
`"texture_name": {}` then `"texture_name": { "identifier": "location" }` and finally `"texture_name": { "identifier": "location", "size": {"X": 2, "Y": 3} }`

### Example 1
```
{ -- Start
 "background1": {
   "identifier": "minecraft:dcqinv/background1", "size": {"X": 176, "Y": 166}
 },
 "background2": {
   "identifier": "minecraft:fletching/background2", "size": {"X": 124, "Y": 155}
 }
} -- End
```

### Texture Pool

The other way you can do this is by using the `"texture_pool"` key instead of the `"identifier"` inside your texture definition, by doing this you can give a name to each of your textures in the texture pool, they can be seen by the code and used by other jsons, keep in mind that if you name a texture here `"identifier"` the texture will be drawn, but the others textures will be still exposed for use.

### Example 2
```
{ -- Start
 "background3": {
   "texture_pool": {
      "texture1": "minecraft:fletching/background4", "size": {"X": 77, "Y": 75},
      "texture2": "minecraft:fletching/background5", "size": {"X": 99, "Y": 95}
   }
 },
 "background6": {
   "identifier": "minecraft:dcqinv/background6", "size": {"X": 100, "Y": 100}
 }
} -- End
```

The texture pool can be used inside a `container_name.json` like this:
```
{ -- Start
 "background3": [
   {
      "identifier": "texture1",
      "positions": [ {"X": 55, "Y": 30} ]
   }
 ]
} -- End
```