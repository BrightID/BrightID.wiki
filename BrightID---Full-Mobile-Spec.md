## Overview

BrightID has two main uses:

* To help users become verified as a unique individual
* To connect users to apps that offer added benefits for being verified as unique

### Individuality Score

A user's individuality score (also called a “brightID score” or just “score”) is what applications look at to determine that a user only has one account in their system--the higher the score (on a scale of 0 to 100), the higher the likelihood that the user exists only once in the system. Different apps may have different score requirements. If an user’s score is too low, it’s an indication of duplicate accounts, and they may be blocked from using the app.

To receive a score, a user must belong to one or more groups. Each group has its own score. The score of a user’s highest-scoring group becomes a user's individual score. Groups can be created with as few as three users.

#### How to Increase a Group's Score
A group's score is determined by its connectivity to other groups with high scores. The better connected a group’s members are, the higher its score will be.

## Onboarding
* When you first run BrightID, you will see an onboarding flow. There will be items in a carousel that include an icon, a heading and subtext.
* Clicking ``Get Started`` will take the user to the sign up screen.

| Mockup  1 |
| --------- | 
| ![Onboarding Flow](https://github.com/BrightID/BrightID/blob/master/images/Onboarding%20Flow.png?raw=true) |

## Sign up
* The user will be asked to add a photo and enter a name (or nym) for themselves. This is what will be sent to other users to help them manage their connections.
* The user's name and image won't be stored on servers or sent to apps.
* Clicking the ``?`` icon will take the user back to the ``Onboarding`` screen.


| Mockup  2 |
| --------- | 
| ![Sign up](https://github.com/BrightID/BrightID/blob/master/images/Sign%20Up.png?raw=true) |

## Home
Display the following:
* Avatar
* Name
* Score
* Number of connections
* Number of groups
* Connect (action)

| Mockup  3 |
| --------- | 
| ![Home](https://github.com/BrightID/BrightID/blob/master/images/Home%20-%20New.png?raw=true) |


## Making a Connection
Connections can be established by two people by meeting in person. 
* Both users need to have the BrightID app installed.
* Each user will open BrightID and hit ``connect`` on the ``Home`` screen. They will see the other person's name and image under ``Nearby People``.
* They each tap the other person's image and then hit ``confirm``. 
* If something looks wrong, they can hit ``cancel`` and start again.
* The other user will also have to tap you and hit ``confirm``. 
* After two parties have confirmed, the connection is established.

| Mockup  4 |
| --------- | 
| ![Home](https://github.com/BrightID/BrightID/blob/master/images/Home%20-%20Nearby.png?raw=true) |

## Connections

In the _Connections_ tab, the user's current connections will be displayed. Clicking the action menu next to the connection will open a menu. One of the options will be "Remove Connection"

Suggested Usage: The user is expected to review their connections for duplicates.  Connections are ordered such that two similar connections will appear next to each other.  If there's a duplicate in their connections, they should arrange a meeting in person and see which connection comes up when they use the BrightID app, and remove the other one. If it's impossible to meet in person, it is suggested to remove both connections. The users need to beware of individuals they don't know well attempting to make a connection -- especially if they do so in a way that bypasses the normal, in-person operation of BrightID.

| Mockup  5 |
| --------- | 
| ![Connections](https://github.com/BrightID/BrightID/blob/master/images/Connections.png?raw=true) |

## Groups
The Groups screen will display eligible groups, current groups, ability to search, and a way to create new groups.
* Once the user has made enough connections to existing members of a group, the user will be automatically invited to join. The group will appear in the _Eligible_ section of the _groups_ tab.  Once the user joined, it will move to the _Current_ section.
* If "X" is selected for a group, it's buried at the bottom of the "eligible" list in case the user changes their mind.
* Eligible Groups are marked "awaiting co-founders" if not all the founders have joined yet. The [creator of the group](#create-group) is automatically joined. Other founders need to join as normal. Groups in the founding stage don't have a score yet.
  * Groups "awaiting co-founders" can be quick joined from Groups display screen
  * There is a "Review Group" screen where groups in the founding stage can be joined or canceled by any of the co-founders

| Mockup  6 |
| --------- | 
| ![Groups](https://github.com/BrightID/BrightID/blob/master/images/Groups.png?raw=true) |


## View Group
* Group Avatar (auto-generated using the photos of two or three founders or other members known to the user)
* Group Name (names of two or three founders or other members known to the user)
* Group Score.  See [__individuality score__](#individuality-score) and [__how to increase a group's score__](#how-to-increase-a-groups-score).

| Mockup  7 |
| --------- | 
| ![View Group](https://github.com/BrightID/BrightID/blob/master/images/View%20Group.png?raw=true) |

## View Group - Actions
After clicking the three dots on the View Group screen, an action item will be displayed: Leave Group

## Group Member - Actions
After clicking the three dots next to a group member, an action item will be displayed: Flag for Removal. The reason can be "Duplicate", "Fake", or "Deceased". A flagged user is marked with a caution icon in group lists and connection lists to alert other users. After being flagged for removal by two group members, a user is removed from a group and can never rejoin it.

| Mockup  8 |
| --------- | 
| ![Group Actions](https://github.com/BrightID/BrightID/blob/master/images/Group%20Action%20Menu.png?raw=true) |

### Leaving a Group
* A user can leave a group at any time from the _View Group_ screen. The user will click the action icon in the top corner and then select 'Leave Group'
* After a user leaves a group, it will move from the _Current_ section to the _Eligible_ section. (The user will be able to join it again)
* After leaving or being removed from a group, it will no longer influence a user's score.

## Create Group
### Select Co-founders
To create a group, the user will click the "plus" icon on the Groups screen. Each group is uniquely identified by its three co-founders, i.e. three co-founders can't create more than one group. The group's creator will choose two co-founders from their list of connections. 

| Mockup  9 |
| --------- | 
| ![Group Actions](https://github.com/BrightID/BrightID/blob/master/images/New%20Group%20-%20Co-founders.png?raw=true) |

### Co-founder Approval
Only one of the co-founders will execute the "create" action. The other two co-founders will see the group displayed in the "Eligible" list on the "Groups" screen in addition to a notification. The group will also be clearly labeled "new."
* The other two co-founders can then join the group as normal. 
* After the group is join by all three co-founders, the group will lose its "new" status and will become eligible for anyone having over 50% connectivity to existing members to join.
* If any of the co-founders decline to join the group (x button), then the group is deleted for all three co-founders. The group creator will have to execute the Create action again to create the group.

## Authorizing other Applications

You can use BrightID to grant other applications the ability to look up your score (without needing to share any other information about yourself). That application can then extend privileges to you based on your score.

We have published [best-practices]( for applications to help them avoid associating BrightIDs with information that could expose someone's real identity--such as names or chat logs.