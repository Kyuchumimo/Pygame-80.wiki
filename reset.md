# reset
🧩 _This function depends on `os` Python 3.x built-in module._  
🧩 _This function depends on `sys` Python 3.x built-in module._  

`reset`

Resets the program.

To simply return to the console, please use [exit](https://github.com/Kyuchumimo/Pygame-80/wiki/exit).

See also:

- [exit](https://github.com/Kyuchumimo/Pygame-80/wiki/exit)

## Example

```py
#####################################

# title:  reset API Command Demo (Python)
# author: StinkerB06, edited by Kyuchumimo
t=0
while True:
    if btn(4): reset()
    cls()
    print("Press Z to reset counter.",1,1)
    print(t,1,8)
    t=t+1

#####################################
```