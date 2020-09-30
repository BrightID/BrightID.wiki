BrightID mobile app is using the [Detox Framework](https://github.com/wix/detox) for end-2-end tests.

# Running tests
## Android
1. Create detox build: `npm run build:detox:android`
1. Start metro bundler in test configuration: `npm run start:detox`
1. In another terminal, start detox test: `npm run test:android`. By default detox will try to launch an emulator named "Pixel_2_XL_API_28". See below for changing this.

## iOS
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

### run in headless mode
Add command line argument `--headless`.

Example: `npm run test:android -- --headless`

### Other
For a full list of available command line options see https://github.com/wix/Detox/blob/master/docs/APIRef.DetoxCLI.md#test

# Testspecs
Overview of things to test. Checked items have a testcase already, tests for unchecked items need to be prepared.
- [x] Signup Screen
  - [x] Edit Photo works
  - [x] Edit Name works
  - [x] brightId creation / navigation works
- [x] Home Screen
  - [x] actionsheet works
  - [x] edit photo works
  - [x] edit name works
  - [x] connection button works
- [x] New Connection Screen
  - [x] Can toggle single<->multi code
  - [x] connection operation works (using fake connections, no real qrcode scanning)
  - [x] Copy button exists
  - [x] Can navigate between scan code and show code screens
- [x] Connections Screen
  - [x] Connections are displayed
  - [ ] Search connections
  - [ ] Sort connections
  - [x] Flag connection as duplicate/fake/deceased
  - [ ] "deleted" connections can be removed
  - [ ] stale connections (waiting state > 2 minutes) can be removed
- [x] Groups Screen
  - [x] Show "no groups" info screen
  - [x] Create group
  - [x] Filter groups by groupname
  - [ ] Filter groups by member name
  - [x] Leave group
  - [x] Invite button is available
  - [x] Invite connection to group
  - [x] promote group member to admin
  - [x] remove admin or regular user from group
- [ ] Apps Screen
  - [ ] linking an app works
  - [ ] deleting an app works
- [ ] Notifications
  - [ ] Being invited to a group
  - [ ] Notification to choose trusted connections
  - [ ] New notifications are displayed in the tabbar
  - [ ] TODO more test cases?
- [ ] Deep linking
  - [ ] TODO test cases?
- [ ] Side menu
  - [ ] Home link
  - [ ] Achievements link
  - [ ] Copy explorer code
  - [ ] Edit profile
  - [ ] Trusted Connections
  - [ ] Contact us
- [ ] Achievements
  - [ ] Achievements get updated correctly
