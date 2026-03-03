### <inventory_name.json> Usually located at <code>assets/dcqinv/map/inventory/<br></code>

Similar to <a href="https://github.com/dcqout/dcqinvcore/wiki/Containers">containers</a>, they can have objects and textures, an entire inventory may look like this, remember to have the right axis, you may want to set them to 1 left,top or 2 left,down (3 is right,top and 4 is right,down) if you don't specify it will default to 1.

### Example
```
{ -- Start
 "label": [ {
   "central": true, "centralized": false,
   "title": "container.inventory",
   "x": 8, "y": 72, "color": -12566464,
   "has_shadow": false
 } ],
 "slot": [ {
   "type": "slot", "texture_offset": {"X": -1, "Y": -1}, "axis": 1,
   "positions": [
      {"X": 8, "Y": 84}, {"X": 26, "Y": 84}, {"X": 44, "Y": 84}, {"X": 62, "Y": 84}, {"X": 80, "Y": 84}, {"X": 98, "Y": 84}, {"X": 116, "Y": 84}, {"X": 134, "Y": 84}, {"X": 152, "Y": 84},
      {"X": 8, "Y": 102}, {"X": 26, "Y": 102}, {"X": 44, "Y": 102}, {"X": 62, "Y": 102}, {"X": 80, "Y": 102}, {"X": 98, "Y": 102}, {"X": 116, "Y": 102}, {"X": 134, "Y": 102}, {"X": 152, "Y": 102},
      {"X": 8, "Y": 120}, {"X": 26, "Y": 120}, {"X": 44, "Y": 120}, {"X": 62, "Y": 120}, {"X": 80, "Y": 120}, {"X": 98, "Y": 120}, {"X": 116, "Y": 120}, {"X": 134, "Y": 120}, {"X": 152, "Y": 120},
      {"X": 8, "Y": 142}, {"X": 26, "Y": 142}, {"X": 44, "Y": 142}, {"X": 62, "Y": 142}, {"X": 80, "Y": 142}, {"X": 98, "Y": 142}, {"X": 116, "Y": 142}, {"X": 134, "Y": 142}, {"X": 152, "Y": 142}
   ]
 } ]
} -- End
```