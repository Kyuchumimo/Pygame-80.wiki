**Disclaimer**: Pygame-80 does not have memory mapping, so **SCN/BDR** is not implemented. However, it is still possible to perform such effects and much more without any problem thanks to the numpy library, it is just a matter of changing the way of programming things, the key is fancy indexing.

First, a copy of the _SCREEN surface must be created as a 3D array so that numpy can understand it.:
```py
SCN = pygame.surfarray.pixels3d(_SCREEN)
```

Then you can use fancy indexing as you wish. Fancy indexing allows you to replace matching elements and thus perform rows, columns and RGB/A color channels level changes. The 3D array is formed as follows:

`SCN[COL, ROW, RGB_INDEX]`

## Parameters

* **COL** : Column
* **ROW** : Row
* **RGB_INDEX** : RGB index ([R, G, B, *A])

> You can use the colon symbol (`:`) to perform slicing on each of the array dimensions.

Here are some examples of some operations you can do:

### If the scanline is between row 45 and 90 and the red channel value is below 128, change the value to 255.
```py
for scnline in range(136):
    if scnline>45 and scnline<90:
        SCN[:,scnline,0][SCN[:,scnline,0] <= 128] = 255
```

### If the scanline is between row 45 and 90, shift it 15 pixels to the right.
```py
for scnline in range(136):
    if scnline>45 and scnline<90:
        SCN[:,scnline] = np.roll(SCN[:,scnline],15,axis=0)
```

Once you have finished making the changes, it is necessary to blit the 3D array and delete the array so that the process repeats every frame 
```py
pygame.surfarray.blit_array(_SCREEN, SCN)
del SCN
```

## Examples

### Example Glitch
Glitch effect using numpy.roll:

![SCN-BDR](https://github.com/Kyuchumimo/Pygame-80/assets/74131798/a972a1c8-83bf-49fe-b97e-28ad2ee186b2)

```py
# 'Change screen offset in every scanline' demo
# author: Vadim, edited by Kyuchumimo

import random

shake=0
d=4

def TIC():
    if btnp()!=0: shake=30

    cls(12)
    print("PRESS ANY KEY TO GLITCH!",54,64)

    if shake>0:
        # poke(0x3FF9+1,math.randomint(-d,d))
        pass # Pygame-80 does not have memory mapping
        shake=shake-1
        # if shake==0: memset(0x3FF9,0,2) 
        pass # Pygame-80 does not have memory mapping.
        
        rng = random.randint(-d,d)
        
        SCN = pygame.surfarray.pixels3d(_SCREEN)
        
        for scnline in range(136):
            # SCN[COL, ROW, RGB_INDEX]
            SCN[:,scnline] = np.roll(SCN[:,scnline],random.randint(-d,d),axis=0)
        
        for scnline in range(240):
            SCN[scnline,:] = np.roll(SCN[scnline,:],rng,axis=0)

        pygame.surfarray.blit_array(_SCREEN, SCN)
        del SCN
```

### Example 256 Colors
The following example displays all 256 possible shades of gray. This can be done with any color.

![](https://github.com/Kyuchumimo/Pygame-80/assets/74131798/c1bdfce3-0074-4408-8768-c702ca19ed92)

```py
# title:  256 shades of gray
# author: Marcuss2, fixed by nesbox, edited by Kyuchumimo
# desc:   Showoff of grayscale
# script: python
# input:  mouse

ADDR = 0x3FC0
palette = 0

def addLight():
    global palette
    
    for i in range(0, 16):
        for j in range(0, 3):
            # poke(ADDR+(i*3)+j, palette)
            pass # Pygame-80 does not have memory mapping
        palette = palette + 1        

def init():
    for i in range(0, 16):
        rect(i*15, 0, 15, 240, i)

init()

def TIC():
    SCN = pygame.surfarray.pixels3d(_SCREEN)
    
    for scnline in range(136):
        if scnline % 8 == 0:
            addLight()
        
        # SCN[COL, ROW, RGB_INDEX]
        for i in range(0, 16):
            for j in range(0, 3):
                SCN[:,scnline,j][SCN[:,scnline,j] == _TIC["PALETTE"][i][j]] = palette
                #SCN[:,scnline,:] = palette
    
    pygame.surfarray.blit_array(_SCREEN, SCN)
    del SCN
    
    palette = 0
```