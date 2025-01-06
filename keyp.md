# keyp
* `keyp(code, hold[NOT SUPPORTED], period[NOT SUPPORTED]) -> pressed`
* `keyp() -> is_any_pressed`

## Parameters
* **code** : the key code we want to check (1..65)
* ~~**hold** : time in ticks before autorepeat~~
* ~~**period** : time in ticks for autorepeat interval~~

## Returns

* **pressed** : a Boolean value which indicates whether or not the specified key is **currently** pressed. 
* **is_any_pressed** : If no keycode is specified, returns a Boolean value indicating if any key is pressed.

## Description

This function returns `True` if the given key is pressed but wasn't pressed in the previous frame. If no keycode is specified, it will return `true` if any key is pressed but wasn't in the previous frame.