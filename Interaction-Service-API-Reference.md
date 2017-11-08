## Calls from the Brightside interaction client
Each request from a user in the system must be signed and timestamped. The timestamp ensures that the if the request is intercepted, it can't be reused.

### Interactions
Interactions will be similar to a transaction on the Bitcoin blockchain. An interaction will include details about the parties involved (public keys), a UTC timestamp of interaction, and the digital signatures of both parties. Interactions will be generated client-side, and sent to the network for verification.

#### createInteraction
Create an interaction using the data generated from the client. This will propagate interaction to all connected nodes.
#### deleteInteraction
Delete an interaction from the social graph. Either party may choose to delete interaction by providing their digital signature This will remove connection from social graph.
#### rateInteraction
Rate an interaction on a scale of 1-10. Give parties the ability to rate an interaction based on their own beliefs.
#### getInteraction
Get details about any interaction.
#### getLastInteraction
Get details about the last interaction of a party by providing their public key. May be useful when initially meeting someone.

### Contacts
#### getAllContacts
Query the social graph and get all direct connections by providing a public key.
#### getVerifiedContacts
Same as getAllContacts, but only return connections that meet the conditions to be considered verified.
#### getUniqueCount
Query the social graph and return the total number of unique parties.

### Uniqueness Verification
#### amIUnique
Retrieve your own uniqueness verification status.

## Calls From Third Party Applications
Third-parties will connect to this service, and request information about the uniqueness of individuals. Additional information, such as the rating of an individual will be determined by processing the social graph and interaction history.
### Uniqueness Verification
#### isUnique
Return information about the uniqueness of individual by providing a public key.
#### getRating
Get the rating associated with a public key.
### Data Storage
#### addBiometricData
Associate biometric data with an public key in the graph. Will only be made available to the third-party providing the information to increase the certainty of uniqueness.