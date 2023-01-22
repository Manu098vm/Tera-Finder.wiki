# PKHeX Plugin
![immagine](https://user-images.githubusercontent.com/52102823/211295838-7f55493f-aa7f-4ae6-abe7-c38f718fc403.png)

Tera-Finder can be used as a Plugin to interface with save files loaded into PKHeX.

Currently the Plugin only works with .NET 7 Builds of PKHeX. Users have to compile PKHeX from its [Source Code](https://github.com/kwsch/PKHeX), or grab the PKHeX Dev Build from [Project Pokémon](https://projectpokemon.org/home/files/file/2445-pkhex-development-build/).

The [PKHeX README](https://github.com/kwsch/PKHeX/blob/master/README.md#building) contains informations about the building process.

Once PKHeX has been built, you can find the program under `pkhex/bin/Debug/net7-windows` or `pkhex/bin/Release/net7-windows`.

In order to use the Plugin:
- Locate the folder with the .NET 7 PKHeX executable
- Create a `plugins` folder next to the PKHeX executable
- Copy-paste the Tera-Finder dlls inside the `plugins` folder
- Launch PKHeX.exe
- Plugins features will be available under `Tools` -> `Tera Finder Plugin`

Ensure to have the [.NET Desktop Runtime 7.0](https://dotnet.microsoft.com/en-us/download/dotnet/7.0) freamwork installed in order to use the application.