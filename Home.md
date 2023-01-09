# Tera Finder Wiki (under construction!)
This is a PKHeX.Core based program that allows to view, edit and calculate seeds for SV Raids. This is the spiritual sequel of my [SVXoroCalc](https://github.com/Manu098vm/SVResearches).
Both a standalone program and a PKHeX Plugin are available for use.

## Overview


## Features:
* Import Poké Portal News in Zip/Folder formats
* Check & Edit Raids from a Save File
* Reverse a Pokémon into its origin Seed to check legality
* Calculate an RNG seeds that results in a Pokémon with given details
* Calculate an RNG seeds that results in wanted rewards
* Generate Legal PK9 files from Raid searches
* Edit Tera Raid related Game Progress/Caught Flags
* Supports localized languages

Powered by [PKHeX](https://github.com/kwsch/PKHeX) and [pkNX](https://github.com/kwsch/pkNX).

## Troubleshooting
**The Launcher does not start**
1. Ensure to have the latest .NET Runtime 6.0 and NET Desktop Runtime 6.0. You can download both from [Here](https://dotnet.microsoft.com/en-us/download/dotnet/6.0). 
2. Launching the app from inside the zip might not work correctly. Please extract the files in a proper folder before launching the exe.

**The Plugins do not show up on the latest PKHeX release**
- The Tera Finder Plugin currently only works on .NET 6 PKHeX builds. Please refer to the [plugin page](https://github.com/Manu098vm/Tera-Finder/wiki/PKHeX-Plugin) for more information.

**The Seed Checker fails to calculate a seed for a Pokémon caught during the latest Raid Event**
- If you're using the Standalone Launcher, you need to replace the PKHeX.Core.dll with the updated one. You can find find that by building the latest commit from the [PKHeX source code](https://github.com/kwsch/PKHeX).
- If you're using the PKHeX Plugin, you need to update PKHeX to the latest commit. You can do that by building the latest commit from the [PKHeX source code](https://github.com/kwsch/PKHeX). 

