# font
🖻 _This function depends on spritesheets (spr) provided in assets/spr filepath._

`font text, x, y, [colorkey], [char width], [char height], [fixed=false], [scale=1]`

## Parameters

* **text** : the string to be printed
* **x** : x coordinate of print position
* **y** : y coordinate of print position
* **colorkey** : the RGB list or HEX color of the color that will be used as transparent color. Not setting this parameter will make the font opaque.
* **char width** : distance between start of each character, in pixels
* **char height** : distance vertically between start of each character, in pixels, when printing multi-line text.
* **fixed** : indicates whether the font is fixed width (defaults to false ie variable width)
* **scale** : font scaling (defaults to 1)

## Description
This function will draw **text** to the screen using the foreground spritesheet as the font. Sprite #256 is used for ASCII code 0, #257 for code 1 and so on. The character 'A' has the ASCII code 65 so will be drawn using the sprite with sprite #321 (256+65).
See the example below

* To simply print text to the screen using the system font, please see print
* To print to the console, please see [trace](https://github.com/Kyuchumimo/Pygame-80/wiki/trace)

## Example
![](https://user-images.githubusercontent.com/74131798/137596818-480b5423-707b-482c-891b-82c3dbd44e5f.png)
```py
#####################################

db16=[[0x14,0x0c,0x1c], [0x44,0x24,0x34], [0x30,0x34,0x6d], [0x4e,0x4a,0x4e],[0x85,0x4c,0x30], [0x34,0x65,0x24], [0xd0,0x46,0x48], [0x75,0x71,0x61], [0x59,0x7d,0xce], [0xd2,0x7d,0x2c], [0x85,0x95,0xa1], [0x6d,0xaa,0x2c], [0xd2,0xaa,0x99], [0x6d,0xc2,0xca], [0xda,0xd4,0x5e], [0xde,0xee,0xd6]]
# title:  Font Demo
# author: PaulR, edited by Kyuchumimo
# desc:   Shows the working of font()
# script: lua


while True:
    cls(db16[0])
    # The # character is ascii code 35
    # so the sprite with ID 256+35 (#291)
    # will be used to draw that character

    # A and B have ascii codes 65 and 66.
    # Sprites 256+65 (#321) and 256+66
    # (#322) will be used to draw those
    # letters

    font('#AB',20,20,db16[2],9,9,True,3)

    # The above prints '#AB' at position
    # 20,20. The sprites use color 2 as
    # transparency colorkey, are drawn 9
    # pixels apart with fixed width and
    # scaled up by a factor of 3

#####################################
```
For list of ASCII codes, please refer to [this link](https://simple.m.wikipedia.org/wiki/ASCII#Extended_ASCII)