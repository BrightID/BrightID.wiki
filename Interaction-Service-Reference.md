## Brightside Service

### Iteractions

Iteractions will be similar to a transaction on the Bitcoin blockchain. An interaction will include details about the parties involved (public keys), a UTC timestamp of interaction, and the digital signatures of both parties. Interactions will be generated client-side, and sent to the network for verification.

#### createIteraction
Create an interaction using the data generated from the client. This will propagate interaction to all connected nodes.
#### deleteIteraction
Delete an interaction from the social graph. Either party may choose to delete interaction by providing their digital signature This will remove connection from social graph.
#### rateInteraction
Rate an interaction on a scale of 1-10. Give parties the ability to rate an interaction based on their own beliefs.
#### getIteraction
Get details about any interaction.
#### getLastInteraction
Get details about the last interaction of a party by providing their public key. May be useful when initially meeting someone.

### Social Graph

The social graph contains all of the data necessary to verify uniqueness. State changes will be mediated by Stellar Consensus Protocol (SCP).

#### getConnections
Query the social graph and get all direct connections by providing a public key.
#### getVerifiedConnections
Same as getConnections, but only return connections that meet the conditions to be considered verified.
#### getUniqueCount
Query the social graph and return the total number of unique parties.

### Account

An account is created when the network encounters an unknown public key. Optional user data can be provided, and accounts can be deleted at any time, removing all established connections.

#### updateKey
Update the public key associated with an account.
#### updateName
Update name associated with an account.
#### deleteAccount
Delete an account from the network.

### Uniqueness Verification

Third-parties will connect to this service, and request information about the uniqueness of individuals. Additional information, such as the rating of an individual will be determined by processing the social graph and interaction history.

#### isUnique
Return information about the uniqueness of individual by providing a public key.
#### getRating
Get the rating associated with a public key.
#### addBiometricData
Associate biometric data with an account on the network. Will only be made available to the third-party providing the information to increase the certainty of uniqueness.