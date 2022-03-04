# music

⚠️ _This function does not work at the moment, please do not use it, otherwise it will return an error._  
🎵 _This function depends on music modules provided in assets/music filepath._

`music [track=-1] [frame=-1] [row=-1](Not supported) [loop=true] [sustain=false](Not supported) [tempo=-1](Not supported) [speed=-1](Not supported)`

...or to stop the music:

`music`

## Parameters
*  **track** : the id of the track to play (0..7)
* **frame** : the index of the frame to play from (0..15)
* ~~**row** : the index of the row to play from (0..63)~~
* **loop** : loop music (true) or play it once (false)
* ~~**sustain** : sustain notes after the end of each frame or stop them (true/false)~~
* ~~**tempo** : play track with the specified tempo~~
* ~~**speed** : play track with the specified speed~~

## Description

This function starts playing a **track**

### Tip

If you call music() within `while True:`, the specified track will restart 60 times per second - probably not what was intended! You'll need to add conditional logic to ensure that the track isn't continuously restarted, for example:

```py
#####################################

musicplaying = False

while True:
    # ensure we only start the music a single time
    if not musicplaying:
        music(0)
        musicplaying = true

#####################################
```