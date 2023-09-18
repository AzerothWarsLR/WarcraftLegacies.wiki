Welcome to the Warcraft Legacies wiki. It contains guidance on contributing changes to the map, as well as explanations of some of the more esoteric Warcraft III mechanics.

## Getting started
1. Clone the `main` branch of the repository to your local machine.
2. Run the `WarcraftLegacies.Launcher` project from Visual Studio or Jetbrains Rider using the `WarcraftLegacies: Test` launch setting.
4. You should get an error saying it can't find your Warcraft 3 path. Navigate to `src\WarcraftLegacies.Launcher\` and open `appsettings.{YOURUSERNAME}.json`. Change the Warcraft3ExecutablePath setting to wherever your Warcraft 3 executable is, then repeat step 2. It should now launch.

## Contribution workflow
Follow these steps to contribute changes to the Warcraft Legacies project.

1. Go here -> https://github.com/AzerothWarsLR/WarcraftLegacies
2. Click on the green "Code" button and copy the HTTPS Url.
3. Go to Github Desktop and create a new repo with that Url.
4. Once you have the repo, pull the main branch.
5. Make a new branch based on main, name it appropiately.
6. Make your changes, stage and commit them. 
When you are ready to push:
7. Go to the repo main branch and check if there are new commits that you do not have on your branch. If there are no new commits, skip to step 12. Otherwise, continue on with step 8.
8. Switch form your branch to the main branch locally.
9. Puil the latest changes from main.
10. Go back to your own branch.
11. Merge main into your branch.
12. Push your changes.
13. Navigate back to https://github.com/AzerothWarsLR/WarcraftLegacies.
14. Make a Pull Request from your branch to either `dev` or `main`.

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