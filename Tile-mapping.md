[map](https://github.com/nesbox/TIC-80/wiki/map) function provides Pygame tile mapping capabilities similar to TIC-80.

### Requirements to provide
* A 128x128 tileset in .bmp format
> Tilesets must be saved in numerical order starting with 0.bmp, then 1.bmp and so on within an assets/map path

* A 2D array deepcopy called VRAM. This 2D array should be arranged with NumPy in mind to be able to do things like NumPy's built-in Fancy Indexing later. 

example:
```
map0 = np.array([[0,1],
                 [2,3]])

VRAM = np.copy(map0)
```

> The map function currently depends on at least the following 2D arrays:
> * VRAM is a deepcopy of a provided 2D array, it is used for tile placement and check for collisions. This 2D array is writable
> * PPU is a deepcopy of VRAM, it is used to change the way the tiles are displayed on the screen, for example, to animate tiles. This 2D array is volatile

One way to make tilemaps is with the use of external tools such as Tiled, then export the tilemap to .csv and convert it into an 2D array for numpy (see [tools/csv-to-array.py](https://github.com/Kyuchumimo/Pygame-80/blob/main/tools/csv-to-array.py))

You can also export map data from TIC-80 to Tiled if you wish through external tools (see [AlRado/TiledMapEditor-TIC-80](https://github.com/AlRado/TiledMapEditor-TIC-80))