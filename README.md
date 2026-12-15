A complete disassembly of the Amiga CD32 game: Zool 2 by Gremlin Graphics.

This is almost fully decoded and it can be re-assembled into a fully working game
(windows tools, batch script and all assets are provided).

I made a few changes to the original game:

    - Option to select one button joystick, two buttons pad or CD32 pad.
    - CD32 pad blue button is now working properly when triggering smart bombs.
    - Darkened the backgrounds of the levels so they interfere less with the foregrounds.
    - Hi-scores are saved in a file.
    - Fixed the pause on CD32 pad (play button to pause, others to resume game).
    - Characters selection and level start screen can now be exited with main button.
    - Fixed a bug when the character is gripping a wall (it should be easier now).
    - Mucho code optimizations.
    - Various bugs fixed.

Note that if the screen turns red at start, you need to copy the libs/lowlevel.library file into your system libs: directory.<br>
Also note that i removed the original CD32 animations and cd tracks (replaced by the .mods).

A work in progress...
