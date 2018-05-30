All project code exists in the `src` folder. The app uses a [redux](https://redux.js.org/) layout:

* App.js
  *  Initializes react-native w/ Redux and React-Navigation 
* AppRoutes.js
  * React-Navigation Stack and Switch navigators
  * This is a central part of the application
  * Currently contains two nav stacks: App and Onboarding
* AppBootstrap
  * This is where we initialize the app with content stored locally / api
* Reducer
  * contains the state of the app. initializing and updating the app state happens here
* Store
  * initializes middleware for the redux store
* Screens
  * Each folder will have an `index.js` file which acts as a higher order react component, passing down state and redux actions into normal react components, where most of the styling and UI logic will be contained
* Actions
  * Actions contain much of the logic of the application, API handling will happen here, constants are used for updating the store