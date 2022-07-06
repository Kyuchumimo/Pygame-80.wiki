# trace
⚠️ _color parameter of this API has no effect for Microsoft Windows operating system._  
🧩 _This function depends on `builtins` Python 3.x built-in module._  

`trace message [color=15]`

## Parameters
* **message** : the message to print in the console.
* **color** : the index of a color in the current palette (0..n)

## Description
This is a service function, useful for debugging your code. It prints the message parameter to the console in the (optional) color specified.

_Tips:_
1. The Python 3.x concatenation operator is `+` (plus)
1. Use the console clear command to clear the output from trace

## Example
![](https://user-images.githubusercontent.com/74131798/137232096-7865c810-4b1a-4850-a1e6-315e6c4b8686.gif)
```py
#####################################

TIC["PALETTE"] = [[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e], [0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]] #DB16
# trace demo
cls()
while True:
    trace('Hello console:' + str(time()))
    trace('This text is blue',8)

#####################################
```
