# Mod Structures
- Mods can be structure in many ways, however ace has set the precendent on how to set it up. All of the tutorials on this page are under the assumption that your following that format and building with hemtt, but most information can be applied to other forms.
- The following will break down what you need to know

## PBOs
- PBOs are the files arma reads. When you work with mods, and ready to either test or publish them, you have to "build" your folders into PBOs. There are three types of building software you can use, the following links will take you to the big three

[Addon Breaker](addon-breaker)

[Mikeros Modding Tools](Mikeros)

[HEMTT](hemtt)

### Requirements for PBOS
- To add a new PBO, you'll need a few basic things, below is what every PBO should include to for it to function

### `$PBOPREFIX$`
- This is a single file, that holds the PBOPREFIX used for the mod. It also tells `hemtt` and other macro's how the file path works. I'd suggest copying the file from another PBO and replacing the final name with the name for the PBO

### config.cpp
- For the most part this file is copy and paste between each one. Because of the structure of this mod, most of the work will be housed in HPPs included into a CPP.
- This file will mainly just #include the other hpps into it, as well as ensure a proper `Cfgpatches` has been set up.

### script_component.hpp
- This is needed for each addon and subaddon. This helps define the component and subcomponents used for the mod.
- Macro's like `GVAR` and `QPATHOF` use this file to define which PBO its looking in, and what it's called. 
- For this to properly work, you'll need to update a few lines to make sure it matches the exact name as the PBO folder name.
