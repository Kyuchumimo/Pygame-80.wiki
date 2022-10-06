# music

⚠️ _This function requires Pygame version 2.1.3.dev6 for the loop parameter to work correctly._  
⚠️ _libxmp does not loop the music by itself, so the Bxx command must always be placed in the last pattern._  
🎵 _This function depends on music modules provided in assets/music filepath._

`music [track=-1] [frame=-1] [row=-1] [loop=True] [sustain=False][NOT SUPPORTED] [tempo=-1] [speed=-1]`

...or to stop the music:

`music`

## Parameters
* **track** : the id of the track to play (0..n)
* **frame** : the index of the frame to play from (0..254)
* **row** : the index of the row to play from (0..63)
* **loop** : loop music (True) or play it once (False)
* ~~**sustain** : sustain notes after the end of each frame or stop them (True/False)~~
* **tempo** : play track with the specified tempo
* **speed** : play track with the specified speed

## Description

This function starts playing a **track**

### Tip

If you call music() within `while True:`, the specified track will restart 60 times per second - probably not what was intended! You'll need to add conditional logic to ensure that the track isn't continuously restarted, for example:

```py
musicplaying = False

def TIC():
    # ensure we only start the music a single time
    if not musicplaying:
        music(0)
        musicplaying = true

#####################################
```