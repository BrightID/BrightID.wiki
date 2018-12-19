# Local environment setup

You'll have to configure your local environment with xcode and / or android studio. Instructions can be found [here](https://facebook.github.io/react-native/docs/getting-started.html) under the 'building projects with native code' tab. **Contrary to the instructions, JDK 8 is the only one that works.**

## Install build tools

1. make sure that `react-native-cli` is installed globally
2. make sure that `yarn` is installed globally

## Update packages with `yarn`

4. `cd` into the `BrightID` sub-directory of `BrightID` (e.g. `BrightID\BrightID`)
5. run `yarn`

# Build
## Build instructions for android:

1. Download [jdk-8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
1. Download [Android Studio](https://developer.android.com/studio/)
1. Download and install [watchman](https://facebook.github.io/watchman/docs/install.html#download-for-windows-beta)
    1. You might have to start watchman manually with `watchman watch-project .` in the `BrightID` sub-directory of `BrightID`.
1. In the SDK manager,  download `Android SDK Platform 26`, `Sources for Android 26`, and `Google API Intel x86 Atom_64 System Image`, and under the `sdk tools tab`, download `26.0.3`. Make sure to check `Show Package Details`
1. Import the `BrightID/android` directory into android studio or open an existing project
1. Open `Android  Virtual Device Manager`
1. Create a new virtual device with `x86 Nougat 26`
1. Launch an emulator running `API 26`
1. Run the command `react-native run-android` 
    1. If the Metro Bundler shows `0.0%`, close the bundler and run `react-native run-android` again.

## Build instructions for iOS:

If you're using `ios`, run `react-native run-ios` in the terminal to launch the app in a simulator. If you'd like to run it on your own device, be sure to use `BrightID.xcworkspace` so that Pods are included.

1. Download [Xcode](https://developer.apple.com/xcode/)
2. Make sure Xcode is set up with the command line tools
3. Run the command `react-native run-ios`
4. If you would like to use a different simulator, run the command `react-native --simulator "iPhone 6s"` or whichever simulator you would like 
5. If there is an error in the package manager after successfully launching BrightID in the emulator, try running `rn-nodeify --hack` and reloading the app. 

# Instructions for running on device

1. If you'd like to try running on your own device, please try following these [instructions](https://facebook.github.io/react-native/docs/running-on-device#docsNav)
2. Run the command `react-native run-android` with the `--appIdSuffix debug` option

In Xcode - if you run into an error with react native camera associated with recursive headers - try to locate the react-native-camera module in xcode - which should be linked when you click `RNCamera` above the error message - double click `<Multiple values>` next to `Framework Search Paths` - you should see three paths `$(SRCROOT)/../../../ios`, `${BUILT_PRODUCTS_DIR}`, and `$(SRCROOT)/../../ios` labeled as recursive - click recursive and change it to `non-recursive` for each path
