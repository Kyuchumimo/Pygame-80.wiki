# line
`line x0 y0 x1 y1 color`

## Parameters
* **x0, y0** : the coordinates of the start of the line
* **x1, y1** : the coordinates of the end of the line
* **color**: the RGB list or HEX color of the desired color

## Description
Draws a straight line from point (**x0**,**y0**) to point (**x1**,**y1**) in the specified **color**.

## Example
![](https://user-images.githubusercontent.com/74131798/137204079-3a21b8ee-c221-4360-9189-1ee4c4cd3dcc.gif)
```py
#####################################

import math
db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
# line demo
pi8=math.pi/8
pi2=math.pi*2

t=0
while True:
    cls(db16[0])

    #lines
    for i in range(math.ceil(t%8),136,8):
        line(i,0,0,135-i,db16[8])
        line(i,135,135,135-i,db16[6])
        t=t+0.01
        
    #prism
    for i in range(int((t/16%pi8)*1000),int((pi2)*1000),int((pi8)*1000)):
        x=68+32*math.cos(i/1000)
        y=68+32*math.cos(i/1000)
        line(135,0,x,y,db16[15])
        line(0,135,x,y,db16[15])

    #Border
    line(0,0,135,0,db16[8])
    line(0,0,0,135,db16[8])
    line(135,0,135,135,db16[6])
    line(0,135,135,135,db16[6])

#####################################
```