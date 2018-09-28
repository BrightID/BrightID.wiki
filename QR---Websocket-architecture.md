Using this method, a server node never stores unencrypted data and never stores encrypted data more than 5 minutes. Further, a node never knows which public keys were used to encrypt the data it's serving.

1. User A finds a server node it can connect to
1. User A presents QR Code
    1. Contents of QR Code:
        1. User A's public key.
        1. A generated Unique retrieval code (UUID)
            1. Two unique retrieval codes will be needed later, but these are created simply by appending "1" to the generated UUID to create the first code, and appending "2" to create the second code.
        1. DNS name or ip address of a server node to which A can connect.
1. User B scans QR code
1. User B ensures that it can connect to the node User A suggested, or the process is restarted until the users find a node they can both connect to.
1. User B encrypts (with User A's public key) the following
    1. name
    1. photo
    1. User B's public key
1. User B sends the encrypted data to the node with the first Unique retrieval code.
1. The node hosts User B's encrypted profile data indexed by the retrieval code, with a TTL of 5 minutes.
1. User A queries the node for the data using the first retrieval code.  If the data is not yet available a web socket connection is opened to wait for the data.
1. At the same time, User B queries the node and waits for a response through an open web socket for the data indexed by the second unique retrieval code. A web socket connection is opened.
1. After User A has User B's data
    1. User A creates a connection request (to connect User A to User B in the graph) and signs it.
    1. User A encrypts (with User B's public key) the following
        1. name
        1. photo
        1. signed connection request (above)
    1. User A sends the encrypted data to the node along with the second retrieval code
1. The node hosts User B's encrypted profile data indexed by the second retrieval code, with a TTL of 5 minutes.
1. User B now receives the data; both Users now have each others' name, photo, and public key
1. User B signs the connection request and sends both public keys and both signed messages to the node api for creating new connections.