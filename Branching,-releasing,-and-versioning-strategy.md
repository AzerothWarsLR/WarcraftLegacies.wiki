### How to release
1. Update the appsettings.json file to contain the new version number and push it to the main branch
2. Using the "Warcraft Legacies: Publish" launch configuration in Visual Studio, publish Warcraft Legacies on your local machine to produce a .w3x file in the `maps\published` directory
3. [Draft a new release on GitHub](https://github.com/AzerothWarsLR/WarcraftLegacies/releases). The name and tag should be the version being released
4. Upload the .w3x file you produced to the release
5. Add release notes to the description field; this can either be a bullet-point list or a Google Doc
6. Publish the release

### Release branches
We have two protected branches, `main` and `dev`. `main` contains all content that is ready for the next release, while `dev` contains any changes to be included in the next upcoming major release.

Contributors may commit content to either `main` or `dev` via Pull Request. All Pull Requests must be approved by [YakaryBovine](https://github.com/YakaryBovine). Changes that substantially impact balance should also be reviewed by a team member competent in that area. If a change contains only bug fixes or numerical balance changes, it should be merged into `main` and `main` should then be merged into `dev`. If the change is larger, it should be merged into `dev`.

All releases are published from the `main` branch. Minor releases simply contain any changes in `main` that have been committed since the last release. Major releases, on the other hand, should contain all changes; thus, `main` should be rebased onto `dev` prior to publishing a release from `main`.

### Versioning
We follow a modified version of [semantic versioning](https://semver.org/). The full version is three integers separated by a dot in the format `OVERHAUL.MAJOR.MINOR`, e.g. `1.16.9`. We increment `OVERHAUL` by 1 when the nature of the game has radically changed, `MAJOR` by 1 when features are added, changed, or removed, or `MINOR` by 1 when bugs are fixed or numerical balances change are made. Incrementing `OVERHAUL` resets `MAJOR` and `MINOR` to 0, and incrementing `MAJOR` resets `MINOR` to 0.

### Release philosophy
We aim to build a game that players can enjoy without experiencing bugs that obstruct their enjoyment. That's not entirely realistic, but we aspire to it anyway. We expect that new features will almost always introduce new bugs. Thus, to have any hope of releasing bug-free versions, we must avoid adding features in the same version that we fix bugs. Instead, we fix all known bugs in Minor versions until we're satisfied, _then_ release features in a subsequent Major version. This should result in there being a fully-fixed Major-Minor version of every Major release that we do.