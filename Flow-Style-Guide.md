If you don't already have [flow](https://flow.org/) installed on your computer, there is a version of flow included in the project's `node_modules` folder. React-native uses flow ^0.67.0. Babel will compile flow types automatically as well.

The most prominent use of flow typing in the codebase will be for declaring props in React Components. You can read more about flow's integration with react [here](https://flow.org/en/docs/react/components/). Another important reason we are using flow is for managing the complexity of redux. We are passing lots of data throughout the react-native application, and flow helps keep track of the data. Here's an example of replacing `prop-types` with flow types:

```
import React from "react";
import { Button, StyleSheet, Text, View } from "react-native";
import PropTypes from "prop-types";

export default class BottomNav extends React.Component {
	static propTypes = {
		navigation: PropTypes.object
	};
	render() {
		return (
	          <View style={styles.container} />
		);
	}
}

```
updated for use with flow types:
```
// @flow

import * as React from 'react';
import { StyleSheet, Text, View } from 'react-native';

type Props = {
  navigation: { navigate: Function },
};

export default class BottomNav extends React.Component<Props> {
  render() {
    return (
      <View style={styles.container} />
		);
	}
}
```

In action dispatchers, its useful to include static typing to help manage the state of the application. To include static types with object destructuring syntax, simply add a second object with flow types:

```
export const setSearchParam = (value: string) => ({
  type: SEARCH_PARAM,
  value
});

export const setUserData = ({
  userToken,
  nameornym,
  avatarUri,
}: {
  userToken: string,
  nameornym: string,
  avatarUri: string,
}) => ({
  type: USER_DATA,
  userToken,
  nameornym,
  avatarUri,
});
```

It isn't necessary to add static types onto every function in the codebase. Flow is designed to be incremental, but its extremely useful.
