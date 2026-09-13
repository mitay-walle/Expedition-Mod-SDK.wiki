[Русский](RU-5.-Architecture)

# Architecture

Each mod is a separate `Assets/Mods/<Name>` folder containing `mod.json` and `Content`. `ModBuildCommand` builds it into a **Content Directory** with its own catalog. Addresses use `expedition-mod://<modId>/…`.

The game and SDK use matching Editor, Addressables, URP and public API versions. `Expedition.ModApi` contains shared configuration source; game services remain in the game.

At startup, `ModCatalogLoader` validates packages in `persistentDataPath/Mods` and loads their catalogs. Game systems find content by **Addressable labels** across all loaded catalogs. Loading is local; changing the mod set requires a restart.

[Content Directories](https://docs.unity3d.com/6000.6/Documentation/Manual/content-directories-introduction.html) remain mounted until Addressables shuts down. Asset owners release their handles after use.
