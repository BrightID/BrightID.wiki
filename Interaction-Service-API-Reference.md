## Calls from the Brightside interaction client
Each request must be signed and timestamped. The timestamp ensures that the if the request is intercepted, it can't be reused, and to establish the order of create and remove operations affecting the same connection.

### Connection Operations
Connection operations are similar to a transaction on the Bitcoin blockchain. Operations are generated client-side, and sent to the network for verification. Verified operations will propagate to all nodes.

#### createConnection
Includes the public keys of the two users involved, an unsigned UTC timestamp, and a timestamp signed by both.

This comes from an interaction that's recorded on the client. 

#### deleteConnection
Either party may choose to delete an interaction by providing an unsigned timestamp and the same timestamp signed with their public key.

This will remove connection from social graph.

### Contacts
#### getAllContacts
Query the social graph and get all direct connections by providing a public key.

### Uniqueness Score
#### getScore
Retrieve your own uniqueness score.

This score, assigned by anti-sybil systems, grades your likelihood of being unique.

## Calls From Third Party Applications
Third-parties will connect to this service, and request information about the uniqueness of individuals. Additional information, such as the rating of an individual will be determined by processing the social graph and interaction history.
### Uniqueness Verification
#### getScore
Return information about the uniqueness of individual by providing a public key.

This score, assigned by anti-sybil systems, grades your likelihood of being unique.
#### getVerifiedContacts
Same as getAllContacts, but instead of returning public keys, returns just a set of the scores of a user's contacts (without the public keys).
The number of contacts a user has and each of their scores is also helpful in determining a user's likelihood of being unique.
### Data Storage
#### addBiometricData
Associate biometric data with an public key. Will only be made available to the third-party providing the information to increase the certainty of uniqueness.