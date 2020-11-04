General development should happen in branches as described in [Git Branching Guide](https://github.com/BrightID/BrightID/wiki/Git-Branching-Guide).

# Preparation

## Set app version
Update the version string in `package.json`. Codepush updates should be bumped as a patch release, while app store updates should be bumped as a minor release. 

## Testing
Before releasing anything, you need to make sure that tests pass:
### Unit tests
Unit tests are executed automatically by github action on every code change. Verify unit tests completed successfully on the master branch at https://github.com/BrightID/BrightID/actions?query=branch%3Amaster+workflow%3Aunittest
### End-2-end tests
Detox end-2-end tests need to be executed manually. Follow instructions at [End-to-end tests](https://github.com/BrightID/BrightID/wiki/End-to-end-tests).
### Test Release build
Do a smoketest of the release build on an emulator or real device. (Should use release builds created from github actions on master branch once they are available). The app might work differently in release vs debug mode.

# Releasing
### CodePush
Code changes that do not required changes to native libraries can be published via code push. Execute the following appcenter commands:
* Android: `appcenter codepush release-react -a BrightID/BrightID-ios -d Staging`
* iOS: `appcenter codepush release-react -a BrightID/BrightID-android -d Staging`
After we have verified that the app is working on staging, you should login to https://appcenter.ms and promote the latest `Staging` update to `Production`.

## Tagging
Only when tests and release builds completed successfully, you should create the release tag in git.

# Releasing
## Staging/testflight
TODO: Describe how to release changes to a limited number of betatesters on iOS and Android

## Production

