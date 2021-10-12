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
```py
#####################################

db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
#Key Test Project
#By Rain_Effect, edited by Kyuchumimo
x=70
y=25
btnLabel=["Up","Down","Left","Right","Btn A","Btn B"]
while True:
    cls([0x1a,0x1c,0x2c])

    print("Key Test Project",x,y)
    print("Btn",x,y+15,db16[2])
    print("1P",x+50,y+15,db16[2])

    for i in range(0,6):
        print(btnLabel[i],x,y+(i+2)*10+5)

    # gamepad 1
        if btn(i):
            print("On",x+50,y+(i+2)*10+5,db16[11])
        else:
            print("Off",x+47,y+(i+2)*10+5,db16[6])

#####################################
```
The gamepad states (On/Off) are updated each frame as you press and release the buttons.**