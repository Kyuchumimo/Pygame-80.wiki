# tri
`tri x1 y1 x2 y2 x3 y3 color`

## Parameters
* **x1, y1** : the coordinates of the first triangle corner
* **x2, y2** : the coordinates of the second corner
* **x3, y3** : the coordinates of the third corner
* **color**: the RGB list or HEX color of the desired color

## Description
This function draws a triangle filled with **color**, using the supplied vertices.

## Example
![](https://user-images.githubusercontent.com/74131798/137422516-67ca6b8c-6f56-4138-a929-3969a704fcfd.gif)
```py
#####################################

import math
db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
# title:  triangle demo
# author: Filippo, edited by Kyuchumimo
# desc:   wiki demo for tri
# script: python
# input:  gamepad
# pal: ARNE16

def Pir(x,y,w,h,cx,cy):
    tri(x,y,w/2+cx,h/2+cy,x+w,y,db16[1])
    tri(x+w,y,w/2+cx,h/2+cy,x+w,y+h,db16[2])
    tri(x,y,w/2+cx,h/2+cy,x,y+h,db16[8])
    tri(x,y+h,w/2+cx,h/2+cy,x+w,y+h,db16[15])

cls(db16[0])
while True:
    for x in range(0,241,28):
        for y in range(0,136,28):
            cx=12*math.sin(time()/30000*(x+y+1))
            cy=12*math.cos(time()/30000*(x+y+1))
            Pir(x,y,25,25,x+cx,y+cy)

#####################################
```