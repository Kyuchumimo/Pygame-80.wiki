# map
🧩 _This function depends on `numpy` library._  
🖻 _This function depends on tilesets provided in assets/map filepath._  
🗎 _This function depends on Comma Separated Values (CSV) files provided in assets/map filepath._

`map [x=0 y=0] [w=30 h=17] [sx=0 sy=0] [colorkey=-1] [scale=1] [remap=nil]`

## Parameters
* **x, y** : The coordinates of the top left map cell to be drawn.
* **w, h** : The number of cells to draw horizontally and vertically.
* **sx, sy** : The screen coordinates where drawing of the map section will start.
* **colorkey** : index (or array of indexes 0.80.0) of the color that will be used as transparent color. Not setting this parameter will make the map opaque.
* **scale** : Map scaling.
* **remap**: An optional exec() function called before every tile is drawn. Using this callback function you can show or hide tiles or create tile animations during the map rendering stage: `"PPU[(PPU == tile)] = tile"`

## Description
The map consists of cells of 8x8 pixels, each of which can be filled with a tile using a map editor.

The map can be up to n₁ cells wide by n₂ deep. For example, `map(5,5,12,10,0,0)` will draw a 12x10 section of the map, starting from map co-ordinates (5,5) to screen position (0,0). `map()` without any parameters will draw a 30x17 map section (a full screen) to screen position (0,0).

The map function’s last parameter is a powerful callback function​ for changing how each cells is drawn. It can be used to replace tiles entirely. Unlike `mset`, which saves changes to the map, this special function can be used to create animated tiles or replace them completely. Some examples include changing tiles to open doorways, hiding tiles used only to spawn objects in your game and even to emit the objects themselves.

## Examples
```py
#####################################

db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
# title:  map() example
# author: Paul59, edited by Kyuchumimo

# fill some of the map with the top left quarter of Ticsy's sprite
# (sprite id#1)
for x in range(0,31):
    for y in range(0,31):
        mset(x,y,1)

while True:
    cls(db16[13])
    # draw a 12x10 section of the map to screen pos (0,0)
    map(5,5,12,10,0,0)

#####################################
```