### <objects.json> Located at <code>assets/dcqinv/map/<br></code>

Creating an object here, requires a mod to set what it does, changing this without changing it's code can break stuff but still `objects.json` can be used to see which objects are available and what arguments they take. Every object must have the `"Type"` key set to `"static"`. Some arguments such as `axis` have a default value so they may not be required by some objects.

### Example

```
{ -- start
 "entity_follow_mouse": {
   "type": "static",
   "arguments": ["axis","startX","startY","endX","endY","back","size","entity"]
 }
} -- end
```

### Use exemple

```
{ -- start
 "entity_follow_mouse": [ {
   "entity": "minecraft:warden",
   "startX": 25,
   "startY": 7,
   "endX": 76,
   "endY": 79,
   "back": 0.0625,
   "size": 17
 } ]
} -- end
```