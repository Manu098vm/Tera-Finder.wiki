This feature serves to determine the RNG Seed that originated a Pokémon that has been caught from a Tera Raid. This can also be used to check the legality of a Pokémon.

![immagine](https://user-images.githubusercontent.com/52102823/211360215-cc692561-16fa-480b-b093-0d46de444279.png)

### How To:
1. Set all the fields based on the Pokémon you want to check. If the Seed Checker is loaded from the PKHeX Plugin, the fields will be automatically set based on the currently selected Pokémon.
2. Click on `Calculate Seed`.
3. The resulted seed as well as the first matching Content Type will be shown in the bottom textbox. If no match can be detected, it'll be notifed as `(INVALID)`.

### Notes:
The Checker is designed to use the PKHeX.Core encounter database to scan through the valid encounters. If the checkers fails on a new Raid Event, please check the [Troubleshooting Page](https://github.com/Manu098vm/Tera-Finder/wiki#troubleshooting) to update your PKHeX.Core.