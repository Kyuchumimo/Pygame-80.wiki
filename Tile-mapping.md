[map](https://github.com/Kyuchumimo/Pygame-80/wiki/map) function provides Pygame tile mapping capabilities similar to TIC-80.

### Requirements to provide
* A 128x128 Bitmap in .bmp format
> .bmp files must be saved in numerical order starting with 0.bmp, then 1.bmp and so on within an assets/map path

* A Comma Separated Values file in .csv format
> .csv files must be saved in numerical order starting with 0.csv, then 1.csv and so on within an assets/map path

The map function currently depends on at least the following 2D arrays:
 * TIC["map"] is a 2D array of a provided .csv file, it is used for tile placement and check for collisions. This 2D array is writable
 * PPU is a deepcopy of TIC["map"], it is used to change the way the tiles are displayed on the screen, for example, to animate tiles. This 2D array is volatile

One way to make tilemaps is with the use of external tools such as Tiled, then export the tilemap to a .csv file

You can also export map data from TIC-80 to Tiled if you wish through external tools (see [AlRado/TiledMapEditor-TIC-80](https://github.com/AlRado/TiledMapEditor-TIC-80))