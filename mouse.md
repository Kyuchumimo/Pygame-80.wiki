# mouse

⚠️ _This function returns a tuple, so it must be unpacked to use it, otherwise it will return an error_

`mouse -> x y left middle right scrollx scrolly`

## Returns
* **x y** : coordinates of the mouse pointer
* **left** : left button is down (true/false)
* **middle** : middle button is down (true/false)
* **right** : right button is down (true/false)
* **scrollx** : x scroll delta since last frame (-1..1)
* **scrolly** : y scroll delta since last frame (-1..1)

## Description
This function returns the mouse coordinates and a boolean value for the state of each mouse button, with true indicating that a button is pressed.