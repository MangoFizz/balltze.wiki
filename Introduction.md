# What is Balltze?
Balltze is a mod for Halo: Combat Evolved PC releases that provides a powerful API that allows to create mods for the game in a simple way. It provides a C++ library with a lot of functions and structures from the game that can be used by other DLLs to modify its behavior and add new features. It also has an scripting engine that allows to create plugins in Lua, having access to the same functions and structures as the C++ library.

It also aims to restore the original Halo: Combat Evolved experience in the PC releases of the game, by fixing bugs and adding missing features from the original Xbox version.

# How to install Balltze?
## Manual
1. [Install Chimera](https://github.com/SnowyMouse/chimera#installation).
2. Create a folder called "mods" (e.g. "D:\Halo Custom Edition\mods").
3. Download and extract the latest release from the releases section.
4. Copy balltze.dll file to your mods folder.

## Mercury
Get Balltze on [Mercury](https://github.com/Sledmine/Mercury) by using the
following command:
```
mercury install balltze
```

# Getting started
Once you have installed Balltze, you just need to open the game and it will create (if does not exists) all the configuration files and folders needed to customize the mod. You can find all the configuration options on the "My Games\Halo CE\balltze\" folder. 