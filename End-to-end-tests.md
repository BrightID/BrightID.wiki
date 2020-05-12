BrightID mobile app is using the [Detox Framework](https://github.com/wix/detox) for end-2-end tests.

## Running tests
### Android
1. Create detox build: `npm run build:detox:android`
1. Start metro bundler in test configuration: `npm run start:detox`
1. In another terminal, start detox test: `npm run test:android`. By default detox will try to launch an emulator named "Pixel_2_XL_API_28". See below for changing this.

### iOS
1. Create detox build: `npm run build:detox:ios`
1. Start metro bundler in test configuration: `npm run start:detox`
1. In another terminal, start detox test: `npm run test:ios`

## How to...
### take screenshots
Add command line argument `--take-screenshots failing`. Detox will take a screenshot for each failing test and save it into the 'artifacts' directory.

Example: `npm run test:android -- --take-screenshots failing`

### run only certain tests
Provide name of the test spec as last command line argument.

Example: `npm run test:android -- home.spec`

### use a different emulator
Add command line argument `--device-name <emulator name>`.

Example: `npm run test:android -- --device-name MyAVD_Name`
