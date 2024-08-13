## sync
`sync [mask=0] [bank=0] [tocart=False]`

To switch between banks, `sync` can be used to either load contents from a asset to runtime, or save contents from the active runtime to a asset. The function can only be called once per frame.

## Parameters
* **mask** : mask of sections you want to switch:
```py
tiles   = 1<<0 # 1
sprites = 1<<1 # 2
map     = 1<<2 # 4
```

`0` - will switch all the sections
`1 | 2 | 4` - will switch only `TILES`, `SPRITES` and `MAP` sections, for example

* **bank** : memory bank (0..n)
* **tocart** : `True` - save memory from runtime to assets, `False` - load data from assets to runtime.

## Description

Use `sync()` to save data you modify during runtime and would like to persist, or to restore runtime data from the assets.  For example, if you have manipulated the runtime memory (e.g. by using [mset](https://github.com/Kyuchumimo/Pygame-80/wiki/mset)), you can reset the active state by calling `sync(0,0,False)`. This resets the whole of runtime to the contents of assets 0.