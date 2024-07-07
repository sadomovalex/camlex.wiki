This page describes how to release Camlex nuget packages:

1. Copy new dll to separate folder. For client version build in Release (SP Online), Release15 (SP2013), Release16 (SP2016), Release19 (SP2019). Each build has 3 output assemblies targeted for net5.0, net452 and netstandard2.0. Copy them all to the following folders structure:
```
camlex.client_x.x.x.x_15
  lib
    net5.0
    net452
    netstandard2.0

camlex.client_x.x.x.x_16
  lib
    net5.0
    net452
    netstandard2.0

camlex.client_x.x.x.x_19
  lib
    net5.0
    net452
    netstandard2.0

camlex.client_x.x.x.x_online
  lib
    net5.0
    net452
    netstandard2.0
```
There will be 12 copied assemblies in total.

2. Create nuspec file (for server OM. Not needed for client OM):
```
nuget spec Camlex.NET.dll
```

3. Copy content of nuspec from previous version and paste it to generated nuspec file for new version (for client version copy nuspec from previous package version for appropriate SP version: camlex.client_x.x.x.x_15, camlex.client_x.x.x.x_16, camlex.client_x.x.x.x_19, camlex.client_x.x.x.x_online)

4. Edit version, release notes and copyright year. For client version also edit id (it should be unique for each targeted version: Camlex.Client.dll, Camlex.Client.2013, Camlex.Client.2016, Camlex.Client.2019)

5. Create lib/net452 (depending on currently used .Net Framework version) subfolder in current folder and move Camlex.NET.dll assembly there

6. Create nupkg file:
```
nuget pack Camlex.NET.dll.nuspec
```

7. Publish package:
```
nuget push Camlex.NET.dll.x.x.x.nupkg -Source https://api.nuget.org/v3/index.json
```

If API key got expired - create new API key in nuget and then save it:
```
nuget setapikey <api_key> -Source https://api.nuget.org/v3/index.json
```