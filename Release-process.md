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
Code changes that do not required changes to native libraries can be published via [Appcenter codepush](https://appcenter.ms). We have a github action set up that automatically releases iOS and Android builds to the codepush Staging deployment. It is triggered by any push to master branch. By default these automated releases are set to "disabled" and "not mandatory".

After we have verified that the app is working on staging, you should login to https://appcenter.ms and promote the latest release from `Staging` to `Production`.

#### Manual releasing to codepush:
Execute the following appcenter commands:
* iOS: `appcenter codepush release-react -a BrightID/BrightID-ios -d Staging`
* Android: `appcenter codepush release-react -a BrightID/BrightID-android -d Staging`

### Google play store
Android Staging and Release builds are created by the `Build Android` workflow.
To get the latest build go to Actions, select `Build Android` workflow and filter on branch `master`. (Direct link: https://github.com/BrightID/BrightID/actions/workflows/build_android.yml?query=branch%3Amaster)

Click on the desired commit and look for build Artifacts.

Download `brightId-release.aab`

Login to the google play store console. Select the BrightID app. Select `Production` under `Release` in the side menu. Select `create new release`. Drag the `app-release.aab` under `App bundles and APKs`. Write the release notes. Save. Then review and submit release.

#### Manual build (not recommended for release through appstore)
To create a new release for android manually:
in `android/app/build.gradle`, you must incrementally bump the `versionCode`, and change the `versionName` to be the same as what's displayed in `package.json`. Make sure that the `node_modules` folder is up to date. In the android folder, run the following command: `./gradlew clean && ./gradlew bundleRelease`. You can find the release here: `android/app/build/outputs/apk/release/`. 


### Apple App Store
1. Make sure that the node_modules folder is up to date.
1. In the ios folder, run `pod install`.  
  a. If there are errors, try `sudo xcode-select --switch /Applications/Xcode.app`
1. Open the project in xcode  
  a. Click on the `BrightID.xcworkspace` file in the `BrightID/ios` directory.  
1. In xcode, select a generic device  
  a. Product > Destination > Build > Any Ios device
1. Stop metro bundler from starting during archive release  
  a. Go to BrightID.xcodeproj > Build Phases > Start Packager > Shell
  b. Change the line `if [ -z "${RCT_NO_LAUNCH_PACKAGER+xxx}" ] ; then` to `if [ -z "${RCT_NO_LAUNCH_PACKAGER+xxx}" && "$CONFIGURATION" == "Debug" ] ; then`
1. Archive   
  a. Product > Archive  
  b. Fix error: edit `hash.hpp` and replace `unary_function` with `__unary_function`  
  c. Fix error: help xcode find the node binary: `sudo ln -s $(which node) /usr/local/bin/node`  
  d. Fix error: `Sandbox: find deny`: BrightID.xcodeproj > Build Settings > All > Build Options > User Script Sandboxing > **No**  
  e. Fix error: `error:0308010C:digital envelope routines::unsupported`: BrightID.xcodeproj > Build Phases > Bundle... > Shell > before `../node_modules/react-native/scripts/react-native-xcode.sh` insert the line `export NODE_OPTIONS=--openssl-legacy-provider`
1. Validate  
  a. Under "BrightID" "Products" "Archives," you should see the new archive. It may open automatically after the archive step. On the right side there is a "Validate App" button which looks greyed out, but click it anyway.
1. Upload to App Store Connect.  
  a. Under "BrightID" "Products" "Archives," click the "Distribute App" button on the far right side above "Validate App"   
  b. Select "App Store Connect."  
  c. Click the arrow button next to "Show in App Store Connect" to continue submitting the app to the store.
1. Submit App  
  a. Click on Apps > BrightId  
  b. Click on the plus icon on the left side under "iOS App."  
  c. Enter the new version number.  
  d. In the submission form, go to "Build" and add the build you uploaded in the previous step.    
  e. If there is a "missing compliance" warning next to the build click it and answer the questions.  
  f. Fill out the rest of the review form.  
  g. Click the "Save" button.  
  h. Click the "Add for Review" button.  

## Tagging
Only when tests, and either google play store, app store, or code-push updates have completed successfully, you should create the release tag in git.
