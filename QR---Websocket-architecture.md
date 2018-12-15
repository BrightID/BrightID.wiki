Using this method, a server node never stores unencrypted data and never stores encrypted data more than 5 minutes. Further, a node never knows which public keys were used to encrypt the data it's serving.

1. User A finds a server node it can connect to
1. User A generates a unique retrieval code (UUID) 16 bytes of random data.
1. User A generates a random 128 bit AES key that will be used one-time for sharing data with User B
    1. the "InitializationVector" used to generate the AES key can be the unique retrieval code
1. User A presents QR Code
    1. Contents of QR Code:
        1. AES key (or a random 16 byte shared secret that was used to create the key) 16 bytes
        1. retrieval code 16 bytes
            1. Two unique retrieval codes will be needed later, but these are created simply by appending "1" to the generated retrieval code to create the first code, and appending "2" to create the second code.
        1. ip address of a server node to which A can connect. 4 bytes
1. At the same time, User A encrypts (with the shared AES key) the following
   1. name
   1. photo
   1. user A's brightID public key
1. User A sends the encrypted data (as an encoded string--this is easier than multipart/form-data, right?) to the node server with the first unique retrieval code (UUID + "1")
1. The node stores the string for a maximum of one minute (this is a guess) before deleting it.
1. User B scans the QR code
1. User B ensures that it can connect to the node User A suggested, or the process is restarted until the users find a node they can both connect to.
1. User B queries the node for the data using the first retrieval code. If the data is not yet available, a web socket connection is opened to wait. (The server can send a url to get the data, or the data itself, whichever makes sense.)
1. User B verifies that the downloaded name and photo match what they expected.
1. User B creates a connection request (to connect User A to User B in the graph) and signs it.
1. User B encrypts (with the shared AES key) the following
    1. name
    1. photo
    1. user B's brightID public key
    1. timestamp used to create the connection request
    1. signed connection request (above)
1. User B sends the encrypted data (as an encoded string--this is easier than multipart/form-data, right?) to the node server with the second unique retrieval code (UUID + "2")
1. User A queries the node for the data using the second retrieval code. If the data is not yet available, a web socket connection is opened to wait. (The server can send a url to get the data, or the data itself, whichever makes sense.)
1. After User A has User B's data
    1. User A creates an identical connection request (to connect User A to User B in the graph) and signs it. 
    1. User A sends both public keys and both signed connection requests to the node api endpoint for creating new connections.