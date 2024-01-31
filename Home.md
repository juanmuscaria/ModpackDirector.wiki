Welcome to the ModpackDirector wiki!
I'm still writing this wiki, in the meantime you can check out both [Mod Director](https://github.com/Janrupf/mod-director/wiki) and [File Director](https://github.com/TerraFirmaCraft-The-Final-Frontier/FileDirector/wiki) for reference, Modpack Director is still compatible with those forms of configuration while adding a few extra modpack.json configurations
```json
{
  "requiresRestart": false, # Allows to force the user to restart the game after modpack installation, in case some mods does not behave correctly with late loading
  "uiTheme": "material-dark" # Allows you to set the ui theme, currently supports, material-oceanic, material-dark and material-light
}
```
Modpack Director also allows you to customize UI texts through `messages.xml`, this file is generated the first time the mod is launcherd and can be edited after