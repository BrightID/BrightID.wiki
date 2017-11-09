## Calls from the Brightside interaction client
Each request must be signed and timestamped. The timestamp ensures that the if the request is intercepted, it can't be reused.

### Interactions
Interactions will be similar to a transaction on the Bitcoin blockchain. An interaction will include details about the parties involved (public keys), a UTC timestamp of interaction, and the digital signatures of both parties. Interactions will be generated client-side, and sent to the network for verification.

#### createInteraction
Create an interaction using the data generated from the client. This will propagate to all connected nodes.
#### deleteInteraction
Delete an interaction from the social graph. Either party may choose to delete an interaction by providing their digital signature. This will remove connection from social graph.

### Contacts
#### getAllContacts
Query the social graph and get all direct connections by providing a public key.
#### getVerifiedContacts
Same as getAllContacts, but only return connections that meet the conditions to be considered verified.

### Uniqueness Verification
#### amIUnique
Retrieve your own uniqueness verification status.

## Calls From Third Party Applications
Third-parties will connect to this service, and request information about the uniqueness of individuals. Additional information, such as the rating of an individual will be determined by processing the social graph and interaction history.
### Uniqueness Verification
#### isUnique
Return information about the uniqueness of individual by providing a public key.
### Data Storage
#### addBiometricData
Associate biometric data with an public key. Will only be made available to the third-party providing the information to increase the certainty of uniqueness.