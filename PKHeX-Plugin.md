# PKHeX Plugin
![immagine](https://user-images.githubusercontent.com/52102823/211295838-7f55493f-aa7f-4ae6-abe7-c38f718fc403.png)

Tera-Finder can be used as a Plugin to interface with save files loaded into PKHeX.

Currently the Plugin only works with .NET 6 Builds of PKHeX. These builds are not available for downloads, hence users have to compile PKHeX from its [Source Code](https://github.com/kwsch/PKHeX).

The [PKHeX README](https://github.com/kwsch/PKHeX/blob/master/README.md#building) contains informations about the building process.

Once PKHeX has been built, you can find the program under `pkhex/bin/Debug/net6` or `pkhex/bin/Release/net6`.

In order to use the Plugin:
- Locate the folder with the .Net 6 PKHeX executable
- Create a `plugins` folder next to the PKHeX executable
- Copy-paste the Tera-Finder dlls inside the `plugins` folder
- Launch PKHeX.exe
- Plugins features will be available under `Tools` -> `Tera Finder Plugin`

Ensure to have the [.NET Desktop Runtime 6.0.12](https://dotnet.microsoft.com/en-us/download/dotnet/6.0) freamwork installed in order to use the application.