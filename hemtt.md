# HEMMT Information

- HEMTT is the building tool we use within the mods I use and many other popular mods. Below is all the information you'll need to know
- HEMMT has a larger wiki which will be provided [here](https://hemtt.dev/installation/index.html)

## Setup 
- To download you'll need to download it from the following [link](https://github.com/BrettMayson/HEMTT/releases/tag/v1.18.1)

- You should include a `tools` folder within your mod, with a `setup.bat` which will download hemtt for you!

## How to use

- Before we get started, to use hemtt you need to use the terminal for VSC. Please make sure you have the proper terminal, and its opened into the proper file path.
- Hemtt has a few key commands, you will find them below.
    - `hemtt build` builds the mod. It's output is put in the `hemttout` folder, under the build folder. This is what you should be using to test and build your mod initially.
    - `hemtt release` builds your mod for release. It ensures that everything is bianrized, and creates keys for your mod. This is what you should be using when you are ready to push your mod to the workshop. This will build under the `release` folder.
    - `hemtt launch` builds your mod and launches your game with the modlist provided in the `project.tml` file. You'll need to set this up manually, with an array of mod id's for each mod.
    - `hemtt photoshoot` will create editor previews for any nonexistent editor preview currently in your code. All you have to do is add in the code for it, and have the file open, and when you run this script it will create them for you!

## Warnings VS errors

- Hemmt works in two ways, warnings and errors.
- Warnings are problems with the code that should be fixed, however isn't going to break the game if they're not. You can choose to ignore them if you wish but for the betterment of you and your players, fix them!
- Errors are probelms with the code that need to be fixed. It will be a big red error and show you what's wrong. These NEED to be fixed otherwise your mod will not build or run.
- ALl of this information will popup in the terminal when you run `hemtt build` or `hemtt release`