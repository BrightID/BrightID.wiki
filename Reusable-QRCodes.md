# Scenario: Zoom meeting with N participants that want to connect.
## Workflow:
 1. User A creates code
 1. Users B,C,...,N scan User A's code, see Connection Preview screen
 1. Users B,C,...,N confirm the connection with User A
 1. User A gets N-1 notifications to connect with other participants  {_Shouldn't this and the next item be users A..N ? All users confirm all other users, right_ --Adam}
 1. User A does for each notification:
    - click on notification.
      -> Other users profile will be loaded, preview Connection screen opens
    - confirm identity of other User by checking presence in zoom meeting
    - confirm connection in app

## Timing notes:
- "Initiator" profile of User A will be deleted after 15 minutes from the profile server. This creates an implicit time window where
the QRCode is valid. If users scan it later they will not find a matching profile.
- "Response" profiles uploaded by B,C,... will be deleted after 15 minutes on the profile server. This creates an implicit
time window in which A has to handle the notification. This prevents accepting old notifications where it might
not be possible any more to verify the user is a human being (e.g. left the zoom meeting).
- We might prefer to download the response profile as soon as the notification comes in (step 4 above), so the notification can already include photo and name of the other user. In this scenario we could add an explicit timeout to the notifications
to prevent connecting to old notifications.

# Attack vectors:
## Attacker tries to make User A connect with a fake/duplicate/impersonated identity
There is no defined 1:1 connecting process. Other users can try to connect to User A with multiple identities or share
the QRCode outside of the zoom meeting. The more people are together in the meeting and the more connection notifications arrive at User A, the easier it will be to slip additional connection requests to User A.

### Mitigation strategy: Limit number of connections per qrcode
In addition to the lifetime of profiles and notifications, limit the number of connections that can be made with User A's qrcode.
### How can this be implemented?
#### Serverside:
Profile server marks initiator profile as "expired" after X downloads. To have a expiration base

Pro:
 - Users scanning the code can get a useful error message ("The QRCode is expired. Please ask User A to create a new qrcode")

Con:
 - profile server has to become stateful with increased complexity
 - User A does not know if his code is still valid, needs to be informed by meeting members to create a new code
#### Clientside:
User A counts incoming connection notifications. Once limit is reached the mobile app
 - clears the qrcode
 - silently drops incoming connection notifications for unknown qrcodes

Pro:
 - User A is in full control. He sees both the remaining lifetime and remaining connection requests. He can inform meeting
   members if his code is exhausted and create a new one.
 - Lifetime/connection limit could be set or updated by User A on demand. (Still the serverside timeout on the profile server
   would be unchanged!)

Con{_? - maybe not; see note_}:
 - Responders will not know if User A still accepts connection notifications. If they confirm the connection too late, the
   notification will be ignored by User A. They will have a "waiting" connection, that will change to "Error, please try again"
   after 2 minutes. {_We could allow anyone who has the profile uuid to destroy the profile. In a group setting no one has a reason to attack this--we'd need https to prevent man-in-the-middle (which we should be using anyway). On the mobile app only the creator would have the responsibility to destroy the profile when the number of connections or time limit is up._ --Adam}

### Effectiveness of mitigation
Limited. Assuming User A does not carefully review and confirm connections it depends if fake connection notifications come early (-> will be confirmed) or late (qrcode already exhausted).

To make sure User A verifies each connection before confirming we need to chose a relatively low limit. We need to find a balance between speeding up connecting in larger groups and not overloading the connection initiator with too many connection notifications.

