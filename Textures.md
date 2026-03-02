### <textures.json> Located at <code>assets/dcqinv/map/<br></code>

Here is where you define your sprites texture location, you must place your sprites inside <code>assets\minecraft\textures\gui\sprites\dcqinv<br></code> or some other folder like <code>assets\minecraft\textures\gui\sprites\fletching</code>

You can define your textures by naming it, giving the location named identifier, and the pixels size <br>
`"texture_name": {}` then `"texture_name": { "identifier": "location" }` and finally `"texture_name": { "identifier": "location", "size": {"X": 2, "Y": 3} }`

### Example 1
`{` -- start<br>
 `"background1": {`<br>
   `"identifier": "minecraft:dcqinv/background1", "size": {"X": 176, "Y": 166}`<br>
 `},`<br>
 `"background2": {`<br>
   `"identifier": "minecraft:fletching/background2", "size": {"X": 124, "Y": 155}`<br>
 `}`<br>
`}` -- end<br>