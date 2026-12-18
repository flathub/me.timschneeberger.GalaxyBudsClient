Create sources.json files using [flatpak-dotnet-generator.py](https://raw.githubusercontent.com/flatpak/flatpak-builder-tools/master/dotnet/flatpak-dotnet-generator.py).
See also https://docs.flatpak.org/en/latest/dotnet.html.

The manifest uses the .NET 11 SDK extension provided by Flathub for runtime 26.08.

```
python flatpak-dotnet-generator.py --freedesktop 26.08 --runtime linux-x64 --dotnet 11 sources-x64.json --only-arches x86_64 ../GalaxyBudsClient/GalaxyBudsClient/GalaxyBudsClient.csproj
python flatpak-dotnet-generator.py --freedesktop 26.08 --runtime linux-arm64 --dotnet 11 sources-arm64.json --only-arches aarch64 ../GalaxyBudsClient/GalaxyBudsClient/GalaxyBudsClient.csproj
```
