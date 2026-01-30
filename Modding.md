This page and the linked branch with changes to the source code of DevilutionX are intended to serve as a guide for creating mods.

Version 1.6.0+

### Simple mods (textdata mods)

During the development some of the game data were extracted to tsv files. Those files represent spreadsheets where columns are separated by TAB (\t). If the changes you want to make in the game are handled by those files the process is straightforward.

You must follow the steps:

- Create a folder for your mod (inside: assets/lua/mods) at the same directory as the devilutionx binary
- Create a init.lua file
- Add your mod logic

#### Example - Wirt in Town
For example, let's create a mod to move Wirt to the town:

- Download the devilution binary
- Create a folder for your mod e.g: `wirt_in_town` (inside the folders: `asset/lua/mods`)
- Create a folder for the `txtdata` and a folder `towners` inside it
- Create a file called towners.tsv

### Binary mods
The following is a list of the bare minimum changes that need to be made in order to create a mod and compile a functioning build for Windows.
   * the name of the project, also used for the name of the program (CMakeLists.txt)
   * game ID, also used to distinguish different builds for Multi Player (Source/diablo.h)
   * game ID for Discord (Source/discord/discord.cpp)
   * names for character and stash files with a password that allows control of compatibility between builds (Source/pfile.cpp)
   * name of the folder used for saving character, stash and user configuration files (Source/utils/paths.cpp)

Compiling builds for all operating systems supported by DevilutionX is possible, but requires additional changes.

[Example](https://github.com/diasurgical/devilutionX/compare/master...ikonomov:DiabloX:Modding-Guidelines) *(DiabloX is only used as an example for the name of the mod.)*