This page describes how to release Camlex nuget packages:

1. Copy new dll to separate folder

2. Create nuspec file:
nuget spec Camlex.NET.dll

3. Copy content of nuspec from previos version and paste it to generated nuspec file for new version

4. Edit version, release notes and copyright year. For client version also edit id (it should be unique for each targeted version: Camlex.Client.dll, Camlex.Client.2013, Camlex.Client.2016, Camlex.Client.2019)

5. Create lib/net452 (depending on currently used .Net Framework version) subfolder in current folder and move Camlex.NET.dll assembly there

6. Create nupkg file:
nuget pack Camlex.NET.dll.nuspec

7. Publish package:
nuget push Camlex.NET.dll.x.x.x.nupkg -Source https://api.nuget.org/v3/index.json