This feature is for calculating Raid encounters based on wanted filters. This allows users to inject RNG seeds to encounter Tera Raids with wanted Item Rewards.

This is not to be confused with legitimate RNG Manipulations. Daily seeds are generated through crypto secure RNG, hence the advances can not be predicted. All the seeds produced by Tera Finder are legal and can be produced naturally by the games.

![immagine](https://user-images.githubusercontent.com/52102823/222398930-9a2dc046-fcfc-4e6c-956b-df887ac1131f.png)

**ONLY LEGAL RAIDS WILL BE COMPUTED!**

### Fields Explanation:
**Seed** - The starting point of the RNG computations the program will do. It doesn't really matter what the starting seed is. By default, the Calculator uses the seed set for the first den in the save file. There are a total of 4,294,967,296 seeds possible.

**Max Calcs** - The amount of computations the program will do. The maximum amount is 4294967295, to scan all the possible seeds. The computation time increases as the amount of Max Calcs increases. The computation time depends on the users' CPU.

**Content** - The Raid Content Type. Different Content Types have different encounter tables. Standard is for 1-5 Stars raids from the base Game. Black is for 6 Stars raids from the base game. Event is for 1-5 Stars raids from Raid Events/Poké Portal News. Event-Mighty is for Unrivaled 7 Stars Raids from Raid Events/Poké Portal News.

**Sandwich Boost** - Every boost level guarantees an extra item roll. 

**Event Index** - This field is used only by Event and Event-Mighty Raids. Each Poké Portal News has up to 10 different Delivery Group IDs. These IDs are known as Event Index, and they're responsible, among other things, to the Species determination. When a Save File is loaded or a Remote Device is connected, Tera Finder does its best to determine a proper Event Index based on the currently selected Raid in the Viewer/Editor window. Users can eventually manually input a different Index for the calculations, if they desire so, but please do note that this modification will not take any effect to the Raid Editor. If using the Reward Calculator without a Save File loaded / Remote Device connected, users have to input the correct Event Index by themselves. This is usually either 0, 1 or 2.

**Show All Results** - If disabled, stop the search after the first result that matches the filters. Ignored if no filter is set.

**Game Info** - Save File infos. The encounters can be different based on those infos. Particularly, the Game Version and the Game Progress differentiate the species available. TID and SID will determine PID mutations for Shinyness. If a Save File is loaded into the program, those fields are filled with data from the Save File itself and can not be modified. If no Save File is loaded, users can edit the Game Info fields at their will.

**Filters** - Pretty self explainatory. Users must set filters based on the wanted Result they want. The `Accurate Search` checkbox will make the search to account for Tera Types and Shinyness. This is required for the `Only Shiny` filter and for the Tera Shards Item filters.

### How To:
1. Set the `Max Calcs` to an amount you feel confident to. As said, the waiting times for calculations will be higher depending on that amount, on the other hand an higher amount will increase the chance to find the wanted results.
2. Set the Filters for the results you want.
3. Click **Search**.
4. If the computations take too much time, you can stop the process by clicking `Stop`. This will show up the results computed until that point (if any).
5. Once the results are found, you have few options. Select a result and right click to show them.
   * **Save All Results as TXT** - Save the whole result table as a TXT file.
   * **Save Selected Results as TXT** - Save only the selected rows as a TXT file.
   * **Send Selected Result to Raid Editor** - Set the current Tera Raid Editor entry to the selected Raid. Check the [Raid Viewer & Editor Page](https://github.com/Manu098vm/Tera-Finder/wiki/Raid-Viewer-&-Editor) for more informations.

### Notes:
- Event Data is Loaded from the save file. If no valid event data is detected, the tool can not generate Raid Event Data. This impact both standard Events and Mighty Events. Users can eventually import Raid Events (known as [Poké Portal News](https://projectpokemon.org/home/search/?q=Pok%C3%A9%20Portal%20Event&quick=1&type=downloads_file&nodes=223)) with the [News Importer](https://github.com/Manu098vm/Tera-Finder/wiki/Raid-Event---Pok%C3%A9-Portal-News-Importer).
- The program is designed to use all the available power your CPU has in order to calculate results as fast as possible. Don't run the Seed searches if you need to run other programs that requires a substantial amount of CPU power.