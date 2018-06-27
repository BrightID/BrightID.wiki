If you'd like to help test or contribute to this project, and you are new to react native / expo, here's a few tips for getting started:

There are two repos, [brightID-rn](https://github.com/BrightID/BrightID/tree/master/BrightID-rn) and [brightID-expo](https://github.com/BrightID/BrightID/tree/master/BrightID-expo). It's easier to get started with the expo client. Download expo on your mobile device, clone the repo, cd into the brightId-expo directory, and install the dependencies:

```
yarn install
yarn start
```

there will be instructions for texting a link to your mobile phone that you can open in expo. You can view the app in the expo client and start developing immediately. If you are running iOS, I haven't been able to successfully enable camera permissions on expo, so that's something to watch out for.

In order to get started with the non-expo repo (brightID-rn), you'll have to configure your local environment with xcode and / or android studio. Instructions can be found [here](https://facebook.github.io/react-native/docs/getting-started.html) under the 'building projects with native code' tab. I found that getting started with xcode is relatively straight forward, but getting started android studio is a little trickier. You have to follow their directions carefully for downloading the **Android 6.0 (marshmellow)** sdk, add an environmental variable `ANDROID_HOME` in your path, and *make sure the android emulator is running prior to running `react native run-android` in the terminal*.  

In order to run the non-expo react-native client, you'll have to install `react-native-cli` globally and run the following the `brightID-rn` directory:

```
// if you haven't already installed it
npm install -g react-native-cli
// cd brightID-rn
yarn install
react-native link
react-native run-android
// or react-native run-ios
```