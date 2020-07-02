***
### **This is still a DRAFT**
***

**Goals:** 
 - Interconnect all participants of a meeting with each other
 - Have the same process work for 1:1 and group connections

**Preconditions:**
 - Everybody has BrightID app installed

## Sequence
Meeting host starts the process by opening the "My Code" screen and showing his QR-Code. DeepLink can also be shared via chat to be available for people joining the meeting later.

All participants will scan the QRCode of host / click on the shared brightid:// link.

### UI Flow for participants
#### initiate the process
1. Open "Scan code" screen and scan code of host
1. "Preview connection" screen comes up
1. participant confirms connection with host. 
1. ~~"Success screen" comes up.~~
1. ~~User dismisses success screen. "Connections" screen comes up as usual, with new connection to host on top.~~

Now the app starts a background process to look for uploaded profiles of other participants.

**Note:** If this is a 1:1 connection the sequence ends here - the background process will run, but never find another uploaded profile in the channel. It will just stop polling after 15 minutes whithout the user noticing.

#### Connecting with other members
Each profile found by the background process is added to an internal connection queue.

While there is at least one entry in the connection queue, a notification entry will exist. The notification says "XX pending connections".

When the user clicks on the Notification, a new screen "Pending connections" will come up with a list of pending connections.

Clicking on each list entry opens the "Preview connection" screen where the user can:
 - confirm the connection or
 - reject the connection or
 - go back to pending connections list

If the user confirmed or rejected a connection, it is removed from the pending connections list.

There is no additional "Success" screen after confirming a connection.

#### Variant in case participant already has an existing connection with host
1. Open "Scan code" screen and scan code of host
2. App knows that there is already a connection existing with host, so it switches directly to the "Pending connections" screen
