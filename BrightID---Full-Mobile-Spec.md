## Overview

BrightID has two main uses:

* To help users become verified as a unique individual
* To connect users to apps that offer added benefits for being verified as unique

## Onboarding
* When you first run BrightID, you will see an onboarding flow. There will be items in a carousel that include an icon, a heading and subtext.
* Clicking ``Get Started`` will take the user to the sign up screen.

| Mockup  1 |
| --------- | 
| ![Onboarding Flow](https://github.com/BrightID/BrightID/blob/master/images/Onboarding%20Flow.png?raw=true) |

## Sign up
* The user will be asked to add a photo and enter a name (or nym) for themselves. This is what will be send to other users to help them manage their connections.
* The user's name and image won't be stored on servers or sent to apps.
* Clicking the ``?`` icon will take the user back to the ``Onboarding`` screen.


| Mockup  2 |
| --------- | 
| ![Sign up](https://github.com/BrightID/BrightID/blob/master/images/Sign%20Up.png?raw=true) |

## Home
Display the following:
* Avatar
* Name
* Trust Score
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

## Managing Connections

In the _Connections_ tab, you'll see your current connections.

You should review your connections often for duplicates.  If there's a duplicate in your connections, arrange a meeting in person. See which connection comes up when you use the BrightID app and remove the other one. If you can't meet in person, you should remove both connections.

Beware of individuals you don't know well attempting to make a connection with you--especially if they do so in a way that bypasses the normal, in-person operation of BrightID.  Remove connections with less-trusted individuals.

## Your Trust Score

Your _trust score_ is what other apps look at to determine whether you're unique.  Different apps may have different trust score requirements.  Your trust score comes from belonging to groups.

To receive a trust score, you must belong to one or more groups.  Each group has its own trust score.  Your trust score is the average of the trust scores of your highest- and lowest-scoring groups.  You can view a group's trust score when deciding whether to join it, keeping in mind that [your own actions in community-building could increase a group's score](#how-to-increase-a-groups-trust-score).

## Groups
The Groups screen will display eligible groups, current groups, ability to search, and a way to create new groups.

* Once you've made enough connections to existing members of a group, you'll be automatically invited to join.  The group will appear in the _Eligible_ section of the _groups_ tab.  Once you've joined, it will move to the _Current_ section.

## View Group
* Group Avatar (can be auto-generated based on existing connections)
* Group Name (names of 3 people the person knows in the group. Can be customized)
* Actions: Leave Group, Customize, Display Rules

### Customize Group
User can give the group a custom name and image. This is only stored on their phone and not shared with anyone.

### Display Rules
This displays the minimum connection settings for the group.

### Leaving a Group

* You can leave a group at any time from the _View Group_ screen. The user will click the action icon in the top corner and then select 'Leave Group'
* After a user leaves a group, it will move from the _Current_ section to the _Eligible_ section. (The user will be able to join it again)
* You may also be automatically removed from a group if you fail to keep up a minimum number connections with members.  This can happen as a group grows or if members remove their connections with you.
* After leaving or being automatically removed from a group it will no longer influence your trust score.
* There is no way for a person to remove you from a group. It is all automated.

### Create Group

To create a group, specify two people from your list of connections to act as co-founders.  Once all the co-founders accept an invitation, the group will be created.

Specify the minimum percentage of connections someone must have to group members to be invited to the group and the minimum percentage of connections they must have to group members to remain in the group.  Invites will be automatically extended and members will be automatically removed based on these percentages.

A group begins as _provisional_ until it reaches the minimum number of members (12), at which point it receives a trust score.  See [__how to increase a group's trust score__](#how-to-increase-a-groups-trust-score).

## Authorizing other Applications

You can use BrightID to grant other applications the ability to see your ID and its associated trust score.  If your trust score is high enough, this allows applications to know that you're unique.

Be careful what information you share with a connected application, because an unscrupulous or insecure app could leak information along with your ID--for example, your real name, or messages you've sent using that app. An application shouldn't display your trust score to other users.

We publish best-practices for businesses to help them avoid associating BrightIDs with information that could expose someone's real identity--such as names or chat logs.

## How to Increase a Group's Trust Score
A group's trust score is determined by its connectivity to other groups with high trust scores. The better connected your members are, the higher your group's score will be.  Connections from other groups are weighted by the number of unique users connecting from the other group divided by the number of members in your group.

Encourage members of your groups to make more connections outside of the group.

