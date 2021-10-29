# print
`print text [x=0 y=0] [color=12] [fixed=false] [scale=1] [smallfont=false] -> text width`

## Parameters
* **text** : any string to be printed to the screen
* **x, y** : coordinates for printing the text
* **color** : the color to use to draw the text to the screen
* **fixed** : a flag indicating whether fixed width printing is required
* **scale** : font scaling
* **smallfont** : use small font if true

## Output
* **text width** : returns the width of the text in pixels.

## Description
This will simply print text to the screen using the font defined in assets. When set to true, the fixed width option ensures that each character will be printed in a 'box' of the same size, so the character 'i' will occupy the same width as the character 'w' for example. When fixed width is false, there will be a single space between each character. Refer to the example for an illustration.

* To use a custom rastered font, check out [font](https://github.com/Kyuchumimo/Pygame-80/wiki/font).
* To print to the console, check out [trace](https://github.com/Kyuchumimo/Pygame-80/wiki/trace).

## Example 1
![](https://user-images.githubusercontent.com/74131798/139366001-a52a8c85-2239-42c1-8382-29e6a052071f.gif)
```py
#####################################

# title:  print centered
# author: Vadim, edited by Kyuchumimo
# desc:   print text perfectly centered
# script: python
# input:  gamepad

cls()
string="my perfectly centered text"
width=print(string,0,-6)
print(string,(240-width)//2,(136-6)//2)

while True:

#####################################