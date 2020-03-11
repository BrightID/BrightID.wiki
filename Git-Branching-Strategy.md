## Permanent Branches
### `Master`
Contains code tested and considered ready for the next scheduled [release](#releases).
#### Pull requests
Each commit to master should be done through a pull request so it can be reviewed before merging. A pull request should first be merged into [`dev`](#dev) for testing.
### `Dev`
Contains code that will be ready in time for the next [release](#releases). Merges into [`master`](#master). Rebases onto master after a [hotfix](#hotfix-branches). Test deployments can be built from `dev`.
## Temporary Branches 
### Feature Branches
These are created for every new feature. Because multiple features may be worked on at the same time, each feature gets its own temporary branch. Feature branches are merged into [`dev`](#dev) when they are ready for testing and integration to be able to go out in the next [release](#releases). They should rebase onto `dev` after another branch is merged.
### Major Update Branches
Major updates that may take longer than a single release cycle use temporary branches that work exactly like [feature branches](#feature-branches). They're merged into [`dev`](#dev) when they're ready for testing and integration into the next [release](#releases).
### Hotfix Branches
These are created as needed. Because multiple hotfixes may be worked on at the same time but finish at different times and need different releases, each hotfix gets its own temporary branch. Hotfix branches are merged into [`master`](#master).
#### Naming
The name of a hotfix branch should begin with `hotfix-`
### Single Developer
If a single developer works on a branch, it doesn't have to be pushed to origin to create a branch there. It can be merged into the appropriate branch locally and then pushed (or a [pull request](pull-requests) created).
## Releases
### Building and Tagging
Releases are always built from the [`master`](#master) branch. Tags are created to coincide with every release build. 
### Schedule
The target release schedule is every two weeks for [BrightID](https://github.com/BrightID/BrightID) and for [BrightID-Node](https://github.com/BrightID/BrightID-Node) and other backend repos as needed to support BrightID.