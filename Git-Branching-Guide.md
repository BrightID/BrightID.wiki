* _[`dev`](#dev) is the branch you will mostly contribute to.  If you're new, please check out [`dev`](#dev) to start working, and make [pull requests](#pull-requests) to the [`dev`](#dev) branch._

## Permanent Branches
### `Master`
`Master` contains tested code that has been [released](#releases) or is about to be released.
#### Pull requests
Commits to master should be done through a pull request from the [`dev` branch](#dev) or a [hotfix branch](#hotfix-branches).

### `Dev`
`Dev` contains code that will probably be ready in time for the next [release](#releases). `Dev` is for testing integrations from feature branches to see if they're ready to be released.

Commits that look like they won't be ready may need to be reverted to avoid interfering with other integration testing. Test deployments can be built from `dev`.

* `Dev` merges into [`master`](#master).
* [hotfixes](#hotfix-branches) merge into `dev` after they've been merged into [`master`](#master).

Because all changes to master come through `dev` or through [hotfixes](#hotfix-branches) that are then merged into `dev`, `dev` should never be behind `master` for long.

## Temporary Branches 
### Feature Branches
Feature branches are created for every new feature. Because multiple features may be worked on at the same time, each feature gets its own temporary branch.

* Feature branches are merged into [`dev`](#dev) when they're ready for integration testing to be able to go out in the next [release](#releases).
* Changes to `dev` can be pulled into a feature branch periodically to make the final merge of the branch smoother.

### Large Update Branches
Large updates that may take longer than a single release cycle use temporary branches that eventually merge into dev. 

* Large Update branches merge into [`dev`](#dev) when they're ready for testing and integration into the next [release](#releases).
* Changes to `dev` can be pulled into a large update branch periodically to make the final merge of the branch smoother.

### Hotfix Branches
Hotfix branches are created as needed. Because multiple hotfixes may be worked on at the same time but finish at different times and need different releases, each hotfix gets its own temporary branch.

* Hotfix branches are merged into [`master`](#master) using a [pull request](#pull-requests).
* Hotfix branches are then merged in [`dev`](#dev) to bring it up-to-date.
* Hotfix branches should be deleted after being merged into both [`master`](#master) and [`dev`](#dev).

#### Naming
The name of a hotfix branch should begin with `hotfix`
### Single Developer
If a single developer works on a temporary branch, it doesn't have to be pushed to origin. It can be merged into the appropriate branch locally and then pushed (or a [pull request](#pull-requests) created).
## Releases
### Building and Tagging
Releases are always built from the [`master`](#master) branch. Tags are created to coincide with every release build. 
### Schedule
The target release schedule is every two weeks for [BrightID](https://github.com/BrightID/BrightID) and [BrightID-Node](https://github.com/BrightID/BrightID-Node) and other backend repos as needed to support BrightID.