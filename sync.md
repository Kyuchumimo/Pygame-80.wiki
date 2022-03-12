## sync
`sync [mask=0] [bank=0] [tocart=false]`

To switch between banks, `sync` can be used to either load contents from a memory bank to runtime, or save contents from the active runtime to a bank. The function can only be called once per frame.

## Parameters
* **mask** : mask of sections you want to switch:
```py
tiles   = 1<<0 -- 1
sprites = 1<<1 -- 2
map     = 1<<2 -- 4
```

`0` - will switch all the sections
`1 | 2 | 4` - will switch only `TILES`, `SPRITES` and `MAP` sections, for example

* **bank** : memory bank (0..n)
* **tocart** : `true` - save memory from runtime to bank/cartridge, `false` - load data from bank/cartridge to runtime.

## Description

Use `sync()` to save data you modify during runtime and would like to persist, or to restore runtime data from the cartridge.  For example, if you have manipulated the runtime memory (e.g. by using [mset](https://github.com/Kyuchumimo/Pygame-80/wiki/mset)), you can reset the active state by calling `sync(0,0,false)`. This resets the whole of runtime memory to the contents of bank 0.