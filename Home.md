
Welcome to the `re-GTA` wiki!

## Extra Features

Alongside the original game code, `re-GTA` implements features and improvements that make the game accessible in a many modern configurations.

### Map View

All [releases (.zip)](https://github.com/Jai-JAP/re-GTA#installation) includes a custom file called `models/menu.txd`. To enable this feature you must replace it in the game directory. Once done that, a "Map" option will be enabled in the Main Menu (the one when you pause the game). As shown in the figure below, the player can navigate the map and place custom way-points (a gray blip) with mouse right button.

![Map View](https://camo.githubusercontent.com/6de3fed16a7883e7637b4fd58112d1176ab8787d950579b690e66e2e0a1fb76a/68747470733a2f2f692e696d6775722e636f6d2f4c73724a3270342e706e67)  
Image 1: VC's map view in action (backported to III)

### Debug Menu

Debug menu provides a series of in-game settings that can be toggled by the user using the mouse. It can be activated by pressing `Control+M`. The following image (1) shows what it looks like. The code that implements this module can be found in `src/extras/debugmenu`{[.cpp](/https://github.com/Jai-JAP/re-GTA/blob/re3/src/extras/debugmenu.cpp) [.h](https://github.com/Jai-JAP/re-GTA/blob/re3/src/extras/debugmenu.h)}.

![Debug Menu](https://camo.githubusercontent.com/13bef7fc988d693a9b292889f514250b3a91c010f4af3baf18178409aeafa619/68747470733a2f2f692e696d6775722e636f6d2f475179554574582e706e67)  
Image 1: Debug Menu in action

## Derived Work

### Platform Ports

-   Nintendo Switch: [https://github.com/AGraber/re3-nx](https://github.com/AGraber/re3-nx)
-   PlayStation Vita: [https://github.com/Rinnegatamante/re3](https://web.archive.org/web/20210903025214/https://github.com/Rinnegatamante/re3)
-   Wii U: [https://github.com/GaryOderNichts/re3-wiiu](https://web.archive.org/web/20210217192923/https://github.com/GaryOderNichts/re3-wiiu/)

### Features

-   [modloader](http://web.archive.org/web/20210906121936/https://github.com/thelink2012/re3/commits/re3-modloader) by `@thelink2012` - load mods assets (e.g. textures) from a folder without replacing the original game files

### Guides

-   [reVC: Graphical Settings](https://hackmd.io/fd3AO6WERxawedSooMvvmg) by `@IlDucci` - comparison with images showcasing the differences of each graphics setting
-   [reVC/3: Files Required to Play](https://hackmd.io/fIKsJ4BaSoWV3sEF2lgQhg) by `@IlDucci` - which files do you need in each version of the game (e.g XBOX or PS2) in order to play `re3/VC`

