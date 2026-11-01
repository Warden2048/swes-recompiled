# StarWarsBattlefrontES Project
The recompilation project for Star Wars Battlefront Elite Squadron.
Running on OpenGL 3.3 and statically recompiled code that has been heavily modified to run on Windows systems. This recompilation aims to bring modern features to Elite Squadron, while preserving the game as the original hardware ages. This project also aims to fully be backwards compatible with original hardware when it comes to network functionality. All changes made to the game that exclude native PSP/PS Vita players will not be implemented unless the offending changes can be avoided by those users. (Such as servers with 32/64 bots, but don't allow original clients such as the PSP to join.)

# Requirements
- A legally obtained copy of ULUS-10390 (Elite Squadron)
- To decrypt the eboot.bin for this game using PPSSPP or a PSP/Vita system with CFW. Alternatively, you might be able to use PSPC to do this, but that is entirely untested.

# Instructions
Extract your game ISO folder so that the PSP_GAME folder sits alongside StarWarsBattlefrontES.exe and the .ini folder inside of a directory of your choice.
Make sure to decrypt your eboot.bin file, instructions can be found on the internet how to do this, or you can join the discord and we will happily help you.

# What Works
- Mouse and keyboard input natively implemented with text input support
- Full multiplayer functionality over LAN/OpenSpy
- Unlocked framerate/resolution controls (see the .ini file)
- Support for Xbox 360/One controllers built-in
- Full game should be playable from start to finish but isn't 100% tested. Please report bugs.
- Dedicated server can host all maps, all eras, including space to ground. Space to ground (CM) is a WIP and still has a few bugs, so please report them in the github issues section.

# What doesn't work
- AdHoc is replaced with LAN, so you will not be able to play via AdHoc with a real PSP/Vita without a plugin on their console. This functionality (native console adhoc) will not be implemented.
