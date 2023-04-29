# C++ API
Balltze provides a C++ library that can be used by other DLLs to modify the game behavior. It provides a lot of functions and structures from the game that can be used to create mods for the game. One of the most important parts of the API are the tag data structures headers, they are generated from the Invader tag definitions and can be used to access the current map tag data from your mod. You can find the documentation of the C++ API [here]().

# Plugins
Balltze can load and manage plugins for the game. They can be loaded on the game startup or on runtime. They can also be unloaded on runtime. They can be loaded from the "My Games\Halo CE\plugins\" folder or from the "mods" folder. You can find the documentation of the plugins [here]().

# Lua scripting
Balltze provides a Lua scripting engine that allows to create plugins in Lua. It provides the same functions and structures as the C++ API. You can find the documentation of the Lua scripting [here]().

# Xbox restored features
Balltze aims to restore the original Halo: Combat Evolved experience in the PC releases of the game, by fixing bugs and adding missing features from the original Xbox version. You can find the list of restored features [here]().

## HUD gamepad button icons
Balltze restores the gamepad button icons in the HUD action prompts, it uses the icons which comes with the stock tagset in the HUD globals by mapping them to a button in a configuration file. However you can add more icons to the HUD globals and set them to a button in the configuration file.

## Gamepad pause button
Allows you to pause the game from your gamepad. Like the icons, it can be configured.

