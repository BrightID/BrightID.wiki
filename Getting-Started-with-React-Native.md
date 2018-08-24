# Local environment setup

In order to get started with the non-expo repo (BrightID-rn), you'll have to configure your local environment with xcode and / or android studio. Instructions can be found [here](https://facebook.github.io/react-native/docs/getting-started.html) under the 'building projects with native code' tab. **Contrary to the instructions, JDK 8 is the only one that works.**

## Install build tools

1. make sure that `react-native-cli` is installed globally
2. make sure that `rn-nodeify` is installed globally
3. make sure that `yarn` is installed globally

# Update packages with `yarn`

This may not be needed if no packages were changed. After a `git pull` see if it compiles without this step.

4. `cd` into the `BrightID-rn` directory
5. run `yarn`

## Fix after running yarn

Everytime you run `yarn` you have to run `rn-nodeify --hack`

6. run `rn-nodeify --hack`

## Additional fix after running yarn on Android

Every time you run `yarn`, `BrightID-rn/node_modules/react-native-camera/android/build.gradle` gets reverted and you have to edit the file again.

7. open the `node_modules/react-native-camera/android` folder
8. at the bottom of the `build.gradle` file, locate the `dependencies` object
9. replace `compileOnly` with `provided` and `implementation` with `compile` such that it looks like the following:

```
dependencies {
  provided 'com.facebook.react:react-native:+'
  provided 'com.facebook.infer.annotation:infer-annotation:+'
  compile "com.google.zxing:core:3.3.0"
  compile "com.drewnoakes:metadata-extractor:2.9.1"
  compile "com.google.android.gms:play-services-vision:${safeExtGet('googlePlayServicesVersion', '12.0.1')}"
  compile "com.android.support:exifinterface:${safeExtGet('supportLibVersion', '27.1.0')}"
  compile "com.android.support:support-annotations:${safeExtGet('supportLibVersion', '27.1.0')}"
  compile "com.android.support:support-v4:${safeExtGet('supportLibVersion', '27.1.0')}"
}

```

10. run the command `react-native run-android` or `react-native run-ios` - your choice ;)

# Build
## Build instructions for android:

1. Download [jdk-8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
2. Download [Android Studio](https://developer.android.com/studio/)
3. In the SDK manager,  download `Android SDK Platform 26`, `Sources for Android 26`, and `Google API Intel x86 Atom_64 System Image`, and under the `sdk tools tab`, download `26.0.3`. Make sure to check `Show Package Details`
4. Import the `BrightID-rn/android` into android studios or open an existing project
5. Open `Android  Virtual Device Manager`
6. Create a new virtual device with `x86 Nougat 26`
7. Launch an emulator running `API 26`
8. Run the command `react-native run-android`
9. If there is an error in the package manager after successfully launching BrightID in the emulator, try running `rn-nodeify --hack` and reloading the app. 


## Build instructions for iOS:

If you're using `ios`, run `react-native run-ios` in the terminal to launch the app in a simulator. If you'd like to run it on your own device, be sure to use `BrightID.xcworkspace` so that Pods are included.

1. Download [Xcode](https://developer.apple.com/xcode/)
2. Make sure Xcode is set up with the command line tools
3. Run the command `react-native run-ios`
4. If you would like to use a different simulator, run the command `react-native --simulator "iPhone 6s"` or whichever simulator you would like 
5. If there is an error in the package manager after successfully launching BrightID in the emulator, try running `rn-nodeify --hack` and reloading the app. 

# Instructions for running on device

If you'd like to try running on your own device, please try following these [instructions](https://facebook.github.io/react-native/docs/running-on-device#docsNav)

In Xcode - if you run into an error with react native camera associated with recursive headers - try to locate the react-native-camera module in xcode - which should be linked when you click `RNCamera` above the error message ` - double click `<Multiple values>` next to `Framework Search Paths` - you should see three paths `$(SRCROOT)/../../../ios`, `${BUILT_PRODUCTS_DIR}`, and `$(SRCROOT)/../../ios` labeled as recursive - click recursive and change it to `non-recursive` for each path
