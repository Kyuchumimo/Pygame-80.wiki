# map
🧩 _This function depends on `numpy` library._  
🖻 _This function depends on tilesets provided in assets/map filepath._  
🗎 _This function depends on Comma Separated Values (CSV) files provided in assets/map filepath._

`map [x=0 y=0] [w=30 h=17] [sx=0 sy=0] [colorkey=-1] [scale=1] [remap=nil]`

## Parameters
* **x, y** : The coordinates of the top left map cell to be drawn.
* **w, h** : The number of cells to draw horizontally and vertically.
* **sx, sy** : The screen coordinates where drawing of the map section will start.
* **colorkey** : index of the color that will be used as transparent color. Not setting this parameter will make the map opaque.
* **scale** : Map scaling.
* **remap**: An optional exec() function called before every tile is drawn. Using this callback function you can show or hide tiles or create tile animations during the map rendering stage: `"PPU[(PPU == tile)] = tile"`

## Description
The map consists of cells of 8x8 pixels, each of which can be filled with a tile using a map editor.

The map can be up to n₁ cells wide by n₂ deep. For example, `map(5,5,12,10,0,0)` will draw a 12x10 section of the map, starting from map co-ordinates (5,5) to screen position (0,0). `map()` without any parameters will draw a 30x17 map section (a full screen) to screen position (0,0).

The map function’s last parameter is a powerful callback function​ for changing how each cells is drawn. It can be used to replace tiles entirely. Unlike `mset`, which saves changes to the map, this special function can be used to create animated tiles or replace them completely. Some examples include changing tiles to open doorways, hiding tiles used only to spawn objects in your game and even to emit the objects themselves.

## Examples
```py
#####################################

# title:  map() example
# author: Paul59, edited by Kyuchumimo

# fill some of the map with the top left quarter of Ticsy's sprite
# (sprite id#1)
for x in range(0,31):
    for y in range(0,31):
        mset(x,y,1)

while True:
    cls(13)
    # draw a 12x10 section of the map to screen pos (0,0)
    map(5,5,12,10,0,0)

#####################################
```