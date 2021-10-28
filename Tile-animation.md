Similar to the remap functionality within the TIC-80 map function,remap in Pygame-80 is intermediary code that can be executed within map to perform code before `map` draws on screen. and thus change the way the tiles are displayed on the pygame screen.

remap in Pygame-80 is designed to manipulate the 2D array called PPU, which is responsible for drawing the current tilemap.

flipping / rotating tiles in Pygame-80 is possible by manipulating the current tileset called ts, however, it can reduce pygame's performance significantly if overused, although in practice it is not very useful, so it is not recommended.