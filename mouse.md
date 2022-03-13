# mouse

⚠️ _This function returns a tuple, so it must be unpacked to use it, otherwise it will return an error_

`mouse -> x y left middle right scrollx scrolly`

## Returns
* **x y** : coordinates of the mouse pointer
* **left** : left button is down (True/False)
* **middle** : middle button is down (True/False)
* **right** : right button is down (True/False)
* **scrollx** : x scroll delta since last frame (-1..1)
* **scrolly** : y scroll delta since last frame (-1..1)

## Description
This function returns the mouse coordinates and a boolean value for the state of each mouse button, with True indicating that a button is pressed.

## Example
```py
#####################################

sw16=[[0x1a,0x1c,0x2c], [0x5d,0x27,0x5d], [0xb1,0x3e,0x53], [0xef,0x7d,0x57], [0xff,0xcd,0x75], [0xa7,0xf0,0x70], [0x38,0xb7,0x64], [0x25,0x71,0x79], [0x29,0x36,0x6f], [0x3b,0x5d,0xc9], [0x41,0xa6,0xf6], [0x73,0xef,0xf7], [0xf4,0xf4,0xf4], [0x94,0xb0,0xc2], [0x56,0x6c,0x86], [0x33,0x3c,0x57]]
# title:  mouse position and buttons
# author: paul59, edited by Kyuchumimo
# script: python
# input:  mouse

GR,YE,WH=6,4,12
barx,bary=10,10

while True:
    x,y,left,middle,right,scrollx,scrolly=mouse()
    
    barx=barx+scrollx
    bary=bary+scrolly
    if barx<1: barx=1
    if bary<1: bary=1

    cls(sw16[0])
    print('Move Mouse:',10,10,sw16[YE])
    print('Position ' + 'x={:03d} y={:03d}'.format(x,y),100,10,sw16[WH])

    print('Press Buttons:',10,20,sw16[YE])
    print('Left ' + str(left),100,20,sw16[WH])
    print('Middle ' + str(middle),100,40,sw16[WH])
    print('Right ' + str(right),100,30,sw16[WH])

    print('Scroll Wheel:',10,80,sw16[YE])
    print('Scroll X',100,80,sw16[WH])
    print('Scroll Y',160,80,sw16[WH])
    rect(100,136/2-barx,8,barx,sw16[GR])
    rect(160,136/2-bary,8,bary,sw16[GR])

#####################################
```
## Example
![mouse0](https://user-images.githubusercontent.com/74131798/158041847-30cab200-3d13-424c-8c59-c880b0cf13bd.gif)
```py
#####################################

db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
# title:  mouse demo
# author: Raidez, edited by Kyuchumimo
# script: python
# input:  mouse

t=0
x=104
y=24

while True:
    mx,my,md,*_=mouse() #get x,y and pressed

    if md:
        x=mx
        y=my

    cls(db16[12])
    spr(1+(t%60)/30,x,y,-1,4)
    t=t+1

#####################################
```
## Example
![mouse1](https://user-images.githubusercontent.com/74131798/158042074-9389280a-b8f3-4acb-84b8-4de73d20c7b5.gif)
```py
#####################################

db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
# title:  demo mouse
# author: Filippo, edited by Kyuchumimo
# desc:   wiki demo mouse
# script: python
# input:  mouse

r=0
while True:
    cls()

    #get mouse info
    x,y,p,*_=mouse()

    #if pressed
    if p: r=r+2
    r=r-1
    r=max(0, min(32, r))

    #draw stuff
    line(x,0,x,136,db16[11])
    line(0,y,240,y,db16[11])
    circ(x,y,r,db16[11])

    #show coordinates
    c='({:03d},{:03d})'.format(x,y)
    print(c,0,0,db16[15],1)

#####################################
```