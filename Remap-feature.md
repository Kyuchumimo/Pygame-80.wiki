Similar to the remap parameter within the TIC-80 map function,remap in Pygame-80 is intermediary code that can be executed within map to perform code before `map` draws on screen. and thus change the way the tiles are displayed on the pygame screen.

remap in Pygame-80 is designed to manipulate the 2D array called PPU, which is responsible for drawing the current tilemap.

flipping / rotating tiles in Pygame-80 is possible by manipulating the current tileset called ts, however, it can reduce pygame's performance significantly if overused, although in practice it is not very useful, so it is not recommended.

Example (by using numpy's fancy indexing):  
`map(0+(xm//8),0,30,20,-(xm%8),0,-1,1,'PPU[(PPU == 228) | (PPU == 229) | (PPU == 244) | (PPU == 245)] += int(time.time()/(1/60))%20//5*2')`
