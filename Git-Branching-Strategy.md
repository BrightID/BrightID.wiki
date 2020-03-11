## Permanent Branches
### `Master`
Contains code tested and considered ready for the next scheduled [release]().
### `Dev`
Contains development code that will be ready in time for the next [release](). Merges into [master](). Rebase onto master after a [hotfix]().
## Temporary Branches
### Feature Branches
These are created for every new feature. Because multiple features may be worked on at the same time, each feature gets its own temporary branch. Feature branches are merged into [Dev]() when they are ready for testing and integration to be able to go out in the next [release]().
### Hotfix Branches
These are created as needed. Because multiple hotfixes may be worked on at the same time, each hotfix gets its own temporary branch. Hotfix branches are merged into [master]().
#### Naming
The name of a hotfix branch should begin with `hotfix-`
## Releases
### Building and Tagging
Releases are always built from the master branch. Tags are created to coincide with every release build. 
### Schedule
The target release schedule is every two weeks for [BrightID](https://github.com/BrightID/BrightID) and for [BrightID-Node](https://github.com/BrightID/BrightID-Node) and other backend repos as needed to support BrightID.