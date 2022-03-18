# cls

`cls [color=0]`

## Parameters

* **color** : index (0..n) of a color in the current palette (defaults to 0)

## Description

This function clears/fills the entire screen using **color**. If no parameter is passed, index 0 of the palette is used.

The function is often called inside a while loop, clearing the screen before each frame, but this is not mandatory. If you're drawing to the entire screen each frame (for example with sprites, the map or primitive shapes) there is no need to clear the screen beforehand.

_Tip_: You can create some interesting effects by not calling cls(), allowing frames to stack on top of each other - or using it repeatedly to "flash" the screen when some special event occurs.

## Example
![](https://user-images.githubusercontent.com/74131798/137247197-df6c901d-6a0d-41ea-abe0-990b928f952b.gif)
```py
#####################################

TIC["PALETTE"] = ((0x14,0x0c,0x1c), (0x44,0x24,0x34), (0x30,0x34,0x6d), (0x4e,0x4a,0x4e), (0x85,0x4c,0x30), (0x34,0x65,0x24), (0xd0,0x46,0x48), (0x75,0x71,0x61), (0x59,0x7d,0xce), (0xd2,0x7d,0x2c), (0x85,0x95,0xa1), (0x6d,0xaa,0x2c), (0xd2,0xaa,0x99), (0x6d,0xc2,0xca), (0xda,0xd4,0x5e), (0xde,0xee,0xd6)) #DB16
# cls demo
c=0
while True:
    #Use Up/Down to change color
    if btnp(0): c=c+1
    if btnp(1): c=c-1

    #Clear with the color
    cls(c)

    #Make a background for the text
    rect(0,0,240,8,0)
    #Ouput a text with function call
    print('cls(' + str(c) + ')  --Use Up/Down to change color')

#####################################
```