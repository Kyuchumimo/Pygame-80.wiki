# pix
🧩 _This function depends on NumPy library._

`pix x y color` Draw a pixel in the specified color

`pix x y -> color` Retrieve a pixel's color

## Parameters
* **x, y** : coordinates of the pixel
* **color** : the index of the palette color to draw

## Returns
* **color** : the RGB list at the specified coordinates.

## Description
This function can read or write individual pixel color values. When called with a **color** argument , the pixel at the specified coordinates is set to that color. When called with only **x** **y** arguments, the color of the pixel at the specified coordinates is returned.

## Examples
### Draw Pixels
![](https://user-images.githubusercontent.com/74131798/137254714-f0b8f0e7-e391-44c6-acb1-c47bfdcb3666.gif)
```py
#####################################

import random
TIC["PALETTE"] = [[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]] #DB16
# demo pix
cls(0)
while True:
    for i in range(0,6001):
        x = random.randint(0,239)
        y = random.randint(0,135)
        #Put a math colored pixel at random place
        color = (time()//1000*x*y)%60
        pix(x,y,color)

#####################################
```
### Read a pixel's color
![](https://user-images.githubusercontent.com/74131798/137262148-ef3b29e0-9a1e-4d30-8058-47c3316514e4.gif)
```py
#####################################

TIC["PALETTE"] = [[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]] #DB16
#demo pix read
t=0
#Draw some background
cls(0)
for i in range(0,16):
    rect(9*i,6*i,6*i,3*i,db16[i])

while True:
    if(t>12): #wait some time
        t=0
        for x in range(0,240,2):                        #every 2 pixel in width
            for y in range(0,136,2):                    #every 2 pixel in height
                c=list(TIC["PALETTE"]).index(pix(x,y))  #take color
                c=(c+1)%15                              #change it
                pix(x,y,c)                              #put it back
    t=t+1

#####################################
```