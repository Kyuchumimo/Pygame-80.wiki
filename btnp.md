# btnp

`btnp [[id, [hold][NOT SUPPORTED], [period][NOT SUPPORTED] ] -> pressed`

## Parameters
* **id** : the id (0..31) of the button we wish to interrogate - see the [key map](key-map) for reference
* ~~**hold** : the time (in ticks) the button must be pressed before re-checking~~
* ~~**period** : the amount of time (in ticks) after **hold** before this function will return `true` again.~~

## Returns
* **pressed** : button is pressed now but not in previous frame (true/false)

## Description
This function allows you to read the status of one of the buttons. It returns `true` only if the key has been pressed since the last frame.