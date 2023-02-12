# Player

### PlayerProfileAcitivity
| Responsibilities | Collaborators |
| --- | --- |
| Display a new window of the selected player's id, username, total score, total # of registered scans, global rank | Player |
| Display a button for other players to send friend request if it is not viewing player's own profile | |
| Display a button for player to edit their username if it is viewing player's own profile  |  |
| Display a button for player to change their passwords if it is viewing player's own profile  |  |
| Display a button for player to check their current friends list if it is viewing player's own profile  |  |
| Display a button for player to check their stored code images if it is viewing player's own profile  |  |

### PlayerProfileEditAcitivity
| Responsibilities | Collaborators |
| --- | --- |
| Display the original value of player user name | Player |
| Validate any changes made to the player's username  |  |
|  |  |


### PlayerActivity
| Responsibilities | Collaborators |
| --- | --- |
| Displays a menu of activity buttons that player can select | Player |
| Connect player to the selected activity after selection |  |


### Friendlist 
| Responsibilities | Collaborators |
| --- | --- |
| Display a list of all players' current friends | Player |
| Display a button that allows Player to select and delete friends |  |
| Display a button that allows player to add another friend through ID |  |


### FriendListEditor
| Responsibilities | Collaborators |
| --- | --- |
| Help adapt the array of friends | FriendList |


### PlayerDB
| Responsibilities | Collaborators |
| --- | --- |
| Create a new player with a unique player id, username, password etc. in the Firebase Firestore database | Player |
| Update the values of a player in the Firebase Firestore database | PlayerDBConnector |
| Read the saved data of a player in the Firebase Firestore database |  |
| Delete a player in the Firebase Firestore database |  |


### PlayerDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | PlayerDB |
|  |  |


### Player
| Responsibilities | Collaborators |
| --- | --- |
| Keeps player's user ID |  |
| Keeps player's username |  |
| Keeps player's password |  |
| Keeps player's total score |  |
| Keeps player's total # of codes scanned |  |
| Keeps player's global rank |  |
| Keeps player's profile link |  |
| Keeps player's current friends' ids |  |
| Keeps player's saved code images |  |

