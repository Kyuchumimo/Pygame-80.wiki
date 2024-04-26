## Native build
Pygame-80 comes out of the box with the ability to export to an executable with [PyInstaller](https://pyinstaller.org/en/stable/).

To install it, simply type `pip3 install pyinstaller` in the terminal of your operating system.

Once installed, go to the directory where your game is located (Use the `cd` command to browse through the directories of your local storage drive on your system.)

This is a typical PyInstaller command. The meaning of these commands is straightforward
* Windows:
`pyinstaller pygame80.py --onefile --noconsole --icon "assets/icon.png" --add-data "assets;assets/"`
* GNU/Linux:
`pyinstaller pygame80.py --onefile --noconsole --icon "assets/icon.png" --add-data "assets:assets/"`

If you need more help with the commands, just type `pyinstaller --help`

Once the process is finished, your executable will be located inside a new folder called "dist"

## HTML build
Although exporting games to browsers is possible with [pygbag](https://github.com/pygame-web/pygbag), doing so requires heavily modifying the code.
This is intended to be implemented in the future, it requires experimentation.