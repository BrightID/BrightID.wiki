# Local environment setup

You'll have to configure your local environment with xcode and / or android studio. Instructions can be found [here](https://facebook.github.io/react-native/docs/getting-started.html) under the 'building projects with native code' tab. **Contrary to the instructions, JDK 8 is the only one that works.**

## Install build tools

1. make sure that `yarn` is installed globally

## Update packages with `yarn`

1. `cd` into the `BrightID` sub-directory of `BrightID` (e.g. `BrightID\BrightID`)
2. run `yarn`

# Build
## Build instructions for android (if you haven't already set up your work environment):

1. Download [jdk-8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
1. Download [Android Studio](https://developer.android.com/studio/)
1. Download and install [watchman](https://facebook.github.io/watchman/docs/install.html#download-for-windows-beta)
    - You might have to start watchman manually with `watchman watch .` in the `BrightID` sub-directory of `BrightID`.
1. In the SDK manager, set up the emulator of your choice. If you do not have an emulator ready to use, download `Android SDK Platform 26`, `Sources for Android 26`, and `Google API Intel x86 Atom_64 System Image`, and under the `sdk tools tab`, download `26.0.3`. Make sure to check `Show Package Details`
1. Import the `BrightID/android` directory into android studio or open an existing project
1. Rename the file `BrightID/android/app/google-services.json-dev` to `BrightID/android/app/google-services`
1. Open `Android  Virtual Device Manager`
1. Create a new virtual device (with the `x86 Nougat 26` if this is your first emulator)
1. Launch an emulator running `API 26` or the API of your choice
1. Run the command `npx react-native run-android --variant=debug --appIdSuffix 'debug'`
    - If the Metro Bundler shows `0.0%`, close the bundler and run the above command again.

### Troubleshooting

If the build fails to install, you may need to run
`cd android`
`./gradlew clean` (or `gradlew clean` on windows)
and try again.


## Build instructions for iOS:

If you're using `ios`, run `react-native run-ios` in the terminal to launch the app in a simulator. If you'd like to run it on your own device, be sure to use `BrightID.xcworkspace` so that Pods are included.

1. Download [Xcode](https://developer.apple.com/xcode/)
2. Make sure Xcode is set up with the command line tools
3. `cd` into the ios folder, and run pod install
4. Open `BrightID.xcworkspace`
5. Open the `Copy Pods Resources` Tab

[[/images/copy_pods_resources.png|copy pods resources]]

6. Highlight all the `.tff` files under `Input Files` and `Output Files` and remove them.

[[/images/tff_files_1.png|tff files one]]

[[/images/tff_files_2.png|tff files two]]

the final `Copy Pods Resources` Tab should look like this: 

[[/images/final_resources.png|final resources]]

7. In the terminal, `cd ..` into the main directory. 
8. Run the command `npx react-native run-ios`
9. If you would like to use a different simulator, run the command `npx react-native --simulator "iPhone 6s"` or whichever simulator you would like 

# Running on a device

If you'd like to try running on your own device, please try following these [instructions](https://facebook.github.io/react-native/docs/running-on-device#docsNav)
