### Protected branches
We have two protected branches, `main` and `dev`. `main` contains all content that is ready for the next release, while `dev` contains any changes to be included in the next upcoming major release.
Contributors may commit content to either `main` or `dev` via Pull Request. All Pull Requests must be approved by [YakaryBovine](https://github.com/YakaryBovine). Changes that substantially impact balance should also be reviewed by a team member competent in that area. Pull Requests should target `main` if they contain only bug fixes or trivial balance changes, and should target `dev` otherwise.

### Releases
All releases are published from the `main` branch. Minor releases simply contain any changes in `main` that have been committed since the last release. Major releases, on the other hand, should contain all changes; thus, `dev` should be back-merged into `main` prior to publishing a release from `main`.