# btn
🕹️ _This function by default only supports 1P ID input_

`btn [id] -> pressed`

## Parameters
* **id** : id (0..7) of the key we want to interrogate
## Output
* **pressed** : button is pressed (True/False)
## Description
This function allows you to read the status of one of the buttons attached to TIC. The function returns `True` if the key with the supplied **id** is currently in the pressed state. It remains `True` for as long as the key is held down. If you want to test if a key was just pressed, use [btnp](https://github.com/Kyuchumimo/Pygame-80/wiki/btnp) instead.
## Example
The following example displays the state of all controllers through checking `btn`:

![](https://user-images.githubusercontent.com/74131798/139356865-ea627d4a-962f-46b0-860a-e9b0b7af8485.gif)
```py
#####################################

sw16=[[0x1a,0x1c,0x2c], [0x5d,0x27,0x5d], [0xb1,0x3e,0x53], [0xef,0x7d,0x57], [0xff,0xcd,0x75], [0xa7,0xf0,0x70], [0x38,0xb7,0x64], [0x25,0x71,0x79], [0x29,0x36,0x6f], [0x3b,0x5d,0xc9], [0x41,0xa6,0xf6], [0x73,0xef,0xf7], [0xf4,0xf4,0xf4], [0x94,0xb0,0xc2], [0x56,0x6c,0x86], [0x33,0x3c,0x57]]
#Key Test Project
#By Rain_Effect,pixelbath, edited by Kyuchumimo
ox=70
oy=15
btnLabel=["Up","Down","Left","Right","Btn A","Btn B","Btn X","Btn Y"]

def printBtnLabels(x, y, headingText):
    print(headingText,x,y,sw16[8])
    for i in range(1,9):
        print(btnLabel[i-1],x,y+i*10,sw16[12])

def printInputState(x, y, headingText, startIdx):
    print(headingText,x,y,sw16[8])
    for i in range(1,9):
        if btn(i-1+startIdx):
            print("On",x,y+i*10,sw16[6])
        else:
            print("Off",x-3,y+i*10,sw16[1])

while True:
    cls(sw16[0])

    print("Key Test Project",ox,oy,sw16[12])

    printBtnLabels(ox-30, oy+15, "Btn")
    printInputState(ox+20, oy+15, "1P", 0)

#####################################
```
The gamepad states (On/Off) are updated each frame as you press and release the buttons.**