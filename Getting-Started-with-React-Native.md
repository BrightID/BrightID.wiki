In order to get started with the non-expo repo (BrightID-rn), you'll have to configure your local environment with xcode and / or android studio. Instructions can be found [here](https://facebook.github.io/react-native/docs/getting-started.html) under the 'building projects with native code' tab. 

Here's instructions for getting BrightID up and running:

1. `cd` into the `BrightID-rn` directory
2. make sure that `react-native-cli` is installed globally
3. make sure that `rn-nodeify` is installed globally 
4. make sure that `yarn` is installed globally
5. run `yarn`
6. run `rn-nodeify --hack`

If you're using `ios`, run `react-native run-ios` in the terminal to launch the app in a simulator. If you'd like to run it on your own device, be sure to use `BrightID.xcworkspace` so that Pods are included.

If you are using `android`, keep following the instructions below:

7. open the `node_modules` folder
8. open `react-native-camera/android`
9. replace `build.gradle` with:

```
def safeExtGet(prop, fallback) {
    rootProject.ext.has(prop) ? rootProject.ext.get(prop) : fallback
}

buildscript {
  repositories {
    jcenter()
    google()
    maven {
      url 'https://maven.google.com'
    }
  }

  dependencies {
    classpath 'com.android.tools.build:gradle:3.0.0'
  }
}

apply plugin: 'com.android.library'

def DEFAULT_COMPILE_SDK_VERSION             = 26
def DEFAULT_BUILD_TOOLS_VERSION             = "26.0.3"
def DEFAULT_TARGET_SDK_VERSION              = 26
def DEFAULT_GOOGLE_PLAY_SERVICES_VERSION    = "12.0.1"
def DEFAULT_SUPPORT_LIBRARY_VERSION         = "27.1.0"

android {
  compileSdkVersion rootProject.hasProperty('compileSdkVersion') ? rootProject.compileSdkVersion : DEFAULT_COMPILE_SDK_VERSION
  buildToolsVersion rootProject.hasProperty('buildToolsVersion') ? rootProject.buildToolsVersion : DEFAULT_BUILD_TOOLS_VERSION

  defaultConfig {
    minSdkVersion 16
    targetSdkVersion rootProject.hasProperty('targetSdkVersion') ? rootProject.targetSdkVersion : DEFAULT_TARGET_SDK_VERSION

    versionCode 1
    versionName "1.0.0"
  }
  lintOptions {
    abortOnError false
    warning 'InvalidPackage'
  }
}

repositories {
  mavenCentral()
  maven {
   url 'https://maven.google.com'
  }
  maven { url "https://jitpack.io" }
  maven {
    // All of React Native (JS, Obj-C sources, Android binaries) is installed from npm
    url "$rootDir/../node_modules/react-native/android"
  }
}

dependencies {
  def googlePlayServicesVersion = rootProject.hasProperty('googlePlayServicesVersion')  ? rootProject.googlePlayServicesVersion : DEFAULT_GOOGLE_PLAY_SERVICES_VERSION
  def supportLibVersion = rootProject.hasProperty('supportLibVersion')  ? rootProject.supportLibVersion : DEFAULT_SUPPORT_LIBRARY_VERSION

  provided 'com.facebook.react:react-native:+'
  provided 'com.facebook.infer.annotation:infer-annotation:+'
  compile "com.google.zxing:core:3.2.1"
  compile "com.drewnoakes:metadata-extractor:2.9.1"
  compile "com.google.android.gms:play-services-vision:$googlePlayServicesVersion"
  compile "com.android.support:exifinterface:$supportLibVersion"
  compile "com.android.support:support-annotations:$supportLibVersion"
  compile "com.android.support:support-v4:$supportLibVersion"
}

```
10. open `react-native-image-picker/android`
11. modify `build.gradle` to use compileSdkVersion version 26 and buildToolsVersion "26.0.3"

```
android {
    compileSdkVersion 26
    buildToolsVersion "26.0.3"

    defaultConfig {
        minSdkVersion 16
        targetSdkVersion 26
        versionCode 1
        versionName computeVersionName()
    }
    lintOptions {
        abortOnError false
    }
}
```
12. Open `react-native-os/android`
13. modify `build.gradle` to use compileSdkVersion version 26 and buildToolsVersion "26.0.3"

```
android {
    compileSdkVersion 26
    buildToolsVersion "26.0.3"

    defaultConfig {
        minSdkVersion 16
        targetSdkVersion 26
        versionCode 1
        versionName "0.2.0"
    }

    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }

    // needed for https://github.com/square/okio/issues/58
    lintOptions {
        abortOnError false
        warning 'InvalidPackage'
    }
}
```
14. open `react-native-randombytes/android`
15. modify `build.gradle` to use compileSdkVersion version 26 and buildToolsVersion "26.0.3"

```
android {
    compileSdkVersion safeExtGet('compileSdkVersion', 26)
    buildToolsVersion safeExtGet('buildToolsVersion', '26.0.3')

    defaultConfig {
        minSdkVersion safeExtGet('minSdkVersion', 16)
        targetSdkVersion safeExtGet('targetSdkVersion', 26)
        versionCode 1
        versionName "1.0"
    }
}
```
16. open `react-native-vector-icons/android`
17. modify `build.gradle` to use `compileSdkVersion` version 26 and `buildToolsVersion` "26.0.3"

```
android {
  compileSdkVersion 26
  buildToolsVersion "26.0.3"

  defaultConfig {
    minSdkVersion 16
    targetSdkVersion 26
    versionCode 1
    versionName "1.0"
  }
  lintOptions {
    abortOnError false
  }
}
```
18. open `react-native-svg/android`
19. modify `build.gradle` to use `compileSdkVersion` version 26 and `buildToolsVersion` "26.0.3"

```
android {
    compileSdkVersion 26
    //noinspection GradleDependency
    buildToolsVersion "26.0.3"

    defaultConfig {
        minSdkVersion 16
        //noinspection OldTargetApi
        targetSdkVersion 16
        versionCode 1
        versionName "1.0"
    }
    lintOptions {
        abortOnError false
    }
}
```
20. run the command `rn-nodeify --hack`
21. run the command `react-native run-android` or `react-native run-ios`

### Instructions for android:

1. Download [Android Studio](https://developer.android.com/studio/)
2. In the SDK manager,  download `Android SDK Platform 25`, `Sources for Android 25`, and `Google API Intel x86 Atom_64 System Image`, and under the `sdk tools tab`, download `25.0.2`. Make sure to check `Show Package Details`
3. Import the `BrightID-rn/android` into android studios or open an existing project
4. Open `Android  Virtual Device Manager`
5. Create a new virtual device with `x86 Nougat 25`
6. Launch an emulator running `API 25`
7. Run the command `react-native run-android`
8. If there is a compilation error, look to see if there is a package under `node_modules` whose name begins with `react-native-*`. If there is an error with a specific package, find it in the node_modules folder, and modify the `android/build.gradle` file so that it uses `compileSdkVersion` version 26 and `buildToolsVersion` "26.0.3"
9. Attempt to recompile.
10. If there is an error in the package manager after successfully launching BrightID in the emulator, try running `rn-nodeify --hack` and reloading the app. 

### Instructions for iOS:

1. Download [Xcode](https://developer.apple.com/xcode/)
2. Make sure Xcode is set up with the command line tools
3. Run the command `react-native run-ios`
4. If you would like to use a different simulator, run the command `react-native --simulator "iPhone 6s"` or whichever simulator you would like 
5. If there is an error in the package manager after successfully launching BrightID in the emulator, try running `rn-nodeify --hack` and reloading the app. 
