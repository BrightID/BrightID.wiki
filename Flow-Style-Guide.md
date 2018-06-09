We are using [flow](https://flow.org/en/), a static type checker for javascript in this project. The main use case for flow is replacing `prop-types` in React Components. You can read more about that [here](https://flow.org/en/docs/react/components/). Another important reason we are using flow is for managing the complexity of redux. We are passing lots of data throughout the react-native application, and flow helps keep track of the data. Here's an example of replacing `prop-types` with flow types:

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
The two main changes are how we import React, and the <Props> addition to React.component. Flow is more comprehensive and easier to debug than `prop-types'. 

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
  


