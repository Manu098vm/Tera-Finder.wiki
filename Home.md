# Tera Finder Wiki (under construction!)
This is a PKHeX.Core based program that allows to view, edit and calculate Raids for Scarlet & Violet. This is the spiritual sequel of my [SVXoroCalc](https://github.com/Manu098vm/SVResearches).
Both a standalone program and a PKHeX Plugin are available for use.

## Overview
Raids in Scarlet & Violet are determined by a 32bit RNG seed, which the game uses to generate Pokémon details/stats and Raid Rewards based on its internal Encounter/Reward tables. 

This tool allows users to calculate the results from given rng seeds, and eventually edit those seeds. 

This means only legal edits are allowed. As such, users won't be able to create illegal/shiny locked Raids.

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
### **The Launcher does not start**
1. Ensure to have the latest .NET Runtime 6.0 and NET Desktop Runtime 6.0. You can download both from [Here](https://dotnet.microsoft.com/en-us/download/dotnet/6.0). 
2. Launching the app from inside the zip might not work correctly. Please extract the files in a proper folder before launching the exe.
3. Launching the app from a Cloud folder might not work correctly.

### **The Plugins do not show up on the latest PKHeX release**
- The Tera Finder Plugin currently only works on .NET 6 PKHeX builds. Please refer to the [plugin page](https://github.com/Manu098vm/Tera-Finder/wiki/PKHeX-Plugin) for more information.

### **The Calculator does not show up any results**
There can be mainly two causes:
1. Ensure the encounter you want is feasable. Not all the Pokémon can be encountered in either Scarlet or Violet, as well as not all the Pokémon can be encountered in any Stars tier. Determined Encounters also have specifics Rewards. Not all the combinations are possible. Moreover, when users complete the Game, they will be locked out of 1-Star and 2-Star Raids. Meaning they can not encounter Tier1-2 Species anymore. I suggest [this Serebii Page](https://www.serebii.net/scarletviolet/teraraidbattles/1star.shtml) to check what encounters are available within the games.
2. Increase the amount of `Max Calcs`. This is the number of results that the program will process. Your result might require an higher amount of calculations. This will require more time.

### **The Seed Checker fails to calculate a seed for a Pokémon caught during the latest Raid Event**
- If you're using the Standalone Launcher, you need to replace the PKHeX.Core.dll with the updated one. You can find find that by building the latest commit from the [PKHeX source code](https://github.com/kwsch/PKHeX).
- If you're using the PKHeX Plugin, you need to update PKHeX to the latest commit. You can do that by building the latest commit from the [PKHeX source code](https://github.com/kwsch/PKHeX). 

### **When using the Raid/Rewards Calculators the PC slows down and the CPU usage skyrockets to 100%**
- The program is designed to use all the available power your CPU has in order to calculate results as fast as possible. Don't run the Seed searches if you need to run other programs that requires a substantial amount of CPU power.

## Support
If you find any bug or you need support, please write a thread in the [Project Pokémon forums](https://projectpokemon.org/home/forums/).
Alternatively, feel free to contact me on my [Discord Server](https://discord.gg/F9nMfvw9sS).