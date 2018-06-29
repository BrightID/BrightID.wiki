If you'd like to help with BrightID, and you are new to react native / expo, here's a few tips for getting started:

There are two directories, [BrightID-rn](https://github.com/BrightID/BrightID/tree/master/BrightID-rn) and [brightID-expo](https://github.com/BrightID/BrightID/tree/master/brightID-expo). It's easier to get started with `brightID-expo]. 

To get started with expo, first [download expo](https://expo.io/) on your mobile device, and after going into the brightId-expo directory in your terminal, run:

```
yarn install
yarn start
```

It's really simple. I recommend following the instructions for texting a link to your mobile phone. You can view the app in the expo client and start developing immediately. On a side note, if you are running iOS, the image picker isn't working because I haven't been able to enable camera permissions on expo, so that's something to watch out for.

In order to get started with the non-expo repo (BrightID-rn), you'll have to configure your local environment with xcode and / or android studio. Instructions can be found [here](https://facebook.github.io/react-native/docs/getting-started.html) under the 'building projects with native code' tab. I found that getting started with xcode is relatively straight forward, but getting started android studio is a little trickier. You have to follow their directions carefully for downloading the **Android 6.0 (marshmallow)** sdk, add an environmental variable `ANDROID_HOME` in your path, and *make sure the android emulator is running prior to running `react native run-android` in the terminal*.  

In order to run the non-expo react-native client, you'll have to install `react-native-cli` globally and run the following the `BrightID-rn` directory:

```
// if you haven't already installed it
npm install -g react-native-cli
// cd BrightID-rn
yarn install
react-native link
react-native run-android
// or react-native run-ios
```
There are plenty of tutorials online for getting started with React Native. Configuring xcode / android studio can be very time consuming. If you run into any errors, open an issue here or find someone on [decstack](https://hub.decstack.com/projects/channels/brightid)