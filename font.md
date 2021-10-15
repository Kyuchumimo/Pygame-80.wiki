# font
_This function depends on spritesheets (spr) provided in assets/spr filepath._

`font text, x, y, [colorkey], [char width], [char height], [fixed=false], [scale=1]`

## Parameters

* **text** : the string to be printed
* **x** : x coordinate of print position
* **y** : y coordinate of print position
* **colorkey** : colorkey : the RGB list or HEX color of the color that will be used as transparent color. Not setting this parameter will make the font opaque.
* **char width** : distance between start of each character, in pixels
* **char height** : distance vertically between start of each character, in pixels, when printing multi-line text.
* **fixed** : indicates whether the font is fixed width (defaults to false ie variable width)
* **scale** : font scaling (defaults to 1)

## Description
This function will draw **text** to the screen using the foreground spritesheet as the font. Sprite #256 is used for ASCII code 0, #257 for code 1 and so on. The character 'A' has the ASCII code 65 so will be drawn using the sprite with sprite #321 (256+65). 