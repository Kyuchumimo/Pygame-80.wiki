# btn
🕹️ _This function by default only supports 1P ID input_

* `btn([id]) -> is_pressed`
* `btn() -> GAMEPADS data`

## Parameters
* **id** : id (0..7) of the key we want to interrogate

## Returns
* **is_pressed** : button is pressed (true/false)
* **GAMEPADS data** : 8-bit value that represents current state of all GAMEPAD button inputs

## Description
This function allows you to read the status of one of the buttons attached to TIC. The function returns `True` if the key with the supplied **id** is currently in the pressed state. It remains `True` for as long as the key is held down. If you want to test if a key was just pressed, use [btnp](https://github.com/Kyuchumimo/Pygame-80/wiki/btnp) instead.
## Example
The following example displays the state of all controllers through checking `btn`:

![](https://user-images.githubusercontent.com/74131798/139356865-ea627d4a-962f-46b0-860a-e9b0b7af8485.gif)
```py
#Key Test Project
#By Rain_Effect,pixelbath, edited by Kyuchumimo
ox=70
oy=15
btnLabel=["Up","Down","Left","Right","Btn A","Btn B","Btn X","Btn Y"]

def printBtnLabels(x, y, headingText):
    print(headingText,x,y,8)
    for i in range(1,9):
        print(btnLabel[i-1],x,y+i*10,12)

def printInputState(x, y, headingText, startIdx):
    print(headingText,x,y,8)
    for i in range(1,9):
        if btn(i-1+startIdx):
            print("On",x,y+i*10,6)
        else:
            print("Off",x-3,y+i*10,1)

def TIC():
    cls(0)

    print("Key Test Project",ox,oy,12)

    printBtnLabels(ox-30, oy+15, "Btn")
    printInputState(ox+20, oy+15, "1P", 0)
```
The gamepad states (On/Off) are updated each frame as you press and release the buttons.**