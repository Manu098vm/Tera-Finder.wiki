This feature requires a valid Scarlet or Violet save file to be loaded into the program, or an ongoing connection to remote device (WiFi or USB). The window allows users to locate all the Outbreaks available in the save file/ram, and eventually edit the contents to get wanted encounters.

![immagine](https://user-images.githubusercontent.com/52102823/230870780-ad982a65-1a86-42b0-8f74-b00ec5841b46.png)

### IMPORTANT NOTES!
* When editings Outbreaks while using the Remote Connection, the device MUST be connected while the game is on the Title Screen. Any editings made past the Title Screen will have no effect.
* The game does basic integrity check on Outbreaks data. Invalid/Illegal data results in no spawns at all.
* Mass Outbreaks are re-rolled every day. This means that if users were to edit an old save file, they would not be able to have the wanted outbreaks. Users must use a Save File exported from the same day they want to inject/modify outbreaks. This same logic also applies to those who use the Connect to Remote Device feature. Please save in-game in the same day before connecting to the program.


### How To Edit Outbreaks:
1. Load the game on the console, save in-game and export the save file with any save manager.
2. Import the Save File in the Tera Finder Launcher (or load it into PKHeX with Tera Finder as Plugin).
3. Click on "Mass Outbreak Viewer/Editor".
4. To make editings, select the wanted Species on the `Species` box
   * Any illegal outbreak (invalid Species or invalid Coordinates for said species) will result in no Spawns.
   * Users can use this [Serebii page](https://www.serebii.net/scarletviolet/massoutbreaks.shtml) to check the available Outbreak Species.
   * When selecting a Legal outbreak species, a pop-up should appear asking to load default values. Click Yes to correctly load a legal outbreak for the species.
   * If the pop-up does not appear, either the Species is invalid or Tera Finder doesn't have it in its Outbreak Database. Users can check the currently missing entries in [this page](https://github.com/Manu098vm/Tera-Finder/wiki/Missing-Outbreak-Entries). Feel free to contribute missing data if you encounter a legit Outbreak for one of the missing Species!
5. Close the Mass Outbreak Editor window and Export the edited save file.
6. Restore the edited Save File with any Save Manager.

### How to Backup and Restore Outbreaks:
* To Export Outbreaks Data:
   1. Select the Outbreaks you want to save/export.
   2. On the top of the Outbreak Editor window, click on Tools -> Dump to JSON.
   3. Select the path where you want to save the data, and click `Save`.
* To Import Outbreaks Data:
   1. Select the Outbreak you want to replace.
   2. On the top of the Outbreak Editor window, click on Tools -> Import from JSON.
   3. Select the Outbreak file you want to restore and click `Open`.