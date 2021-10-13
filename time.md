# time
`time -> ticks` elapsed since game start

## Returns
* **ticks** : the number of _milliseconds_ elapsed since the game was started

## Description
This function returns the number of _milliseconds_ elapsed since the game began execution. Useful for keeping track of time, animating items and triggering events.

## Example
![](https://user-images.githubusercontent.com/74131798/137072908-c932778e-8363-44bf-a87d-ea451d75067a.gif)
```py
#####################################

# time demo

while True:
    cls()
    #Show rising time
    print('Seconds elapsed: {}'.format(time()/1000))  
 
    #Blink warning
    if(time()%500>250):
        print('Warning!',0,30)
 
    #After 2 seconds show this message
    if(time()>2000):
        print('Fugit inreparabile tempus',0,60)

#####################################
```