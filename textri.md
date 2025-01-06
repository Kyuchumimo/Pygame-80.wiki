🐢 _This function works, but can cause serious slowdowns with its use. Needs optimizations_

* `textri [x1] [y1] [x2] [y2] [x3] [y3] [u1] [v1] [u2] [v2] [u3] [v3] [use_map=False] [trans=-1]`

## Parameters

* **x1, y1** : the screen coordinates of the first corner
* **x2, y2** : the screen coordinates of the second corner
* **x3, y3** : the screen coordinates of the third corner
* **u1, v1** : the UV coordinates of the first corner
* **u2, v2** : the UV coordinates of the second corner
* **u3, v3** : the UV coordinates of the third corner
* **use_map** : if False (default), the triangle's texture is read from `SPRITES`.
* **trans** : index of the color that will be used as transparent

### A note on UV Coordinates

These can be thought of as the window inside `SPRITES`. Note that the sprite sheet in this case is treated as a single large image, with U and V addressing its pixels directly, rather than by sprite ID. So for example the top left corner of sprite #2 would be located at `u=16` (horizontal), `v=0` (vertical).


## Description

This function draws a triangle filled with texture from `SPRITES`.

### Use in 3D graphics

This function does **not** perform perspective correction, so it is not generally suitable for 3D graphics (except in some constrained scenarios). In particular, if the vertices in the triangle have different 3D depth, you may see some distortion.