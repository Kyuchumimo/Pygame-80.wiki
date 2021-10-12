# btn
`btn [id] -> pressed`

## Parameters
* **id** : id (0..7) of the key we want to interrogate (see the key map for reference)
## Output
* **pressed** : button is pressed (true/false)
## Description
This function allows you to read the status of one of the buttons attached to TIC. The function returns `true` if the key with the supplied **id** is currently in the pressed state. It remains `true` for as long as the key is held down. If you want to test if a key was just pressed, use btnp instead,
## Old example courtesy of Rain_Effect:
![](https://user-images.githubusercontent.com/74131798/137026159-a4895fc0-6351-47fe-ae5f-6fe97e0dd5de.gif)
```
#Key Test Project
#By Rain_Effect, edited by Kyuchumimo
x=70
y=25
btnLabel=["Up","Down","Left","Right","Btn A","Btn B"]
while True:
    cls([0x1a,0x1c,0x2c])

    print("Key Test Project",x,y)
    print("Btn",x,y+15,[0x30,0x34,0x6d])
    print("1P",x+50,y+15,[0x30,0x34,0x6d])

    for i in range(0,6):
        print(btnLabel[i],x,y+(i+2)*10+5)

    # gamepad 1
        if btn(i):
            print("On",x+50,y+(i+2)*10+5,[0x6d,0xaa,0x2c])
        else:
            print("Off",x+47,y+(i+2)*10+5,[0xd0,0x46,0x48])
```
The gamepad states (On/Off) are updated each frame as you press and release the buttons.**