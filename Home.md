Welcome to the Warcraft Legacies wiki. It contains guidance on contributing changes to the map, as well as explanations of some of the more esoteric Warcraft III mechanics.

## Getting started
1. Clone the `main` branch of the repository to your local machine.
2. Run the `WarcraftLegacies.Launcher` project from Visual Studio or Jetbrains Rider using the `WarcraftLegacies: Test` launch setting.
4. You should get an error saying it can't find your Warcraft 3 path. Navigate to `src\WarcraftLegacies.Launcher\` and open `appsettings.{YOURUSERNAME}.json`. Change the Warcraft3ExecutablePath setting to wherever your Warcraft 3 executable is, then repeat step 2. It should now launch.

## Editing object data
Warcraft Legacies uses a custom build system; map files are stored as .json instead of binaries, which makes editing object data and committing it a little complicated. Here's how you can do it:
1. Clone the repository to your local machine.
2. Run the `WarcraftLegacies.Launcher` project from Visual Studio using the `WarcraftLegacies: MapData to W3X` launch etting.
3. Check the `maps` folder; you should have a new folder called `WarcraftLegacies.w3x`.
4. Open `WarcraftLegacies.w3x` using the Warcraft 3 World Editor.
5. Make any changes you want to make in the Editor, then save the map.
6. Using Visual Studio, run `WarcraftLegacies: W3X to MapData`.
7. Your changes should now be reflected in the `mapdata\WarcraftLegacies` folder. These changes can be committed back to version control.

## Code Documentation
* Documentation specific to this project can be found [here](https://azerothwarslr.github.io/WarcraftLegacies/). It is still a work-in-progress.
* You will also need to understand the Warcraft 3 API. Unfortunately documentation is scarce, but method signatures can be found [here](https://github.com/Drake53/War3Api/blob/master/src/War3Api.Common/Common/Common.cs). I recommend using [Hive Workshop](https://www.hiveworkshop.com/) Discord or forum if you need more information.