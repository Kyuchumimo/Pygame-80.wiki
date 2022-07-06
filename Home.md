|  | Specifications |
| ------------- | ------------- |
| Resolution  | Customizable display, Defaults to 240x136 pixel display - windowed scaled mode display  |
| Color  | Customizable color palette (chosen from 24-bit colorspace), Defaults to Sweetie 16  |
| Input  | 1 gamepad with 8 buttons / mouse / keyboard  |
| Sprites  | Defaults to 256 foreground sprites and 256 background tiles (8x8 pixel)  |
| Map  | Customizable tiles  |
| Sound  | Customizable channels, Defaults to 4 channels  |
| Code  | Customizable Python3 script size  |
| Memory  | No memory mapping  |
| Bankswitching  | Customizable banks  |

## Running your game
Pygame-80 uses a command line argument approach to offer an experience as close to TIC-80.

Pygame-80 needs sys.argv[1] to execute code inside the library and save progress in an external file with its own name, so to run a game, the command would be the following:  
**WINDOWS**  
`>python pygame80.py yourgame`  
**GNU/LINUX**  
`~@ python3 pygame80.py yourgame`  

## Limitations
* Pygame-80 does not come integrated with editors, so external programs must be used.
Some of the recommended free and crossplatform programs for the development of the assets are the following:  
**Code**: [Thonny](https://thonny.org) (Windows, Mac and Linux)  
**Tilesets / Spritesheets**: [GIMP](https://www.gimp.org/) (Windows, Mac and Linux)  
**Audio (sfx / music)**: [OpenMPT](https://openmpt.org) (Windows. Mac and Linux (using Wine>=1.8)), [Audacity](https://www.audacityteam.org) (Windows, Mac and Linux)  
**Tilemaps**: [Tiled](https://www.mapeditor.org) (Windows, Mac and Linux)  
