# tstamp
_This function depends on time Python 3.x built-in module._

`tstamp -> timestamp`

## Return
* **timestamp** : the current Unix timestamp in seconds

## Description
This function returns the number of _seconds_ elapsed since January 1st, 1970. This can be quite useful for creating persistent games which evolve over time between plays.

## Example
![](https://user-images.githubusercontent.com/74131798/137442895-ba21cadb-70b3-4564-a529-8438ad725e67.gif)
```py
#####################################

db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
# title: timestamp demo

while True:
    cls(db16[15])

    # Display the current time stamp
    current = tstamp()
    print('Timestamp: {}'.format(current), 10, 10, db16[1])

#####################################
```