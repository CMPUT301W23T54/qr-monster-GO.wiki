# Player

### PlayerProfileAcitivity
| Responsibilities | Collaborators |
| --- | --- |
| Display a new window of the selected player's id, username, total score, total # of registered scans, global rank etc, gotten from PlayerDataStorageController | PlayerDataStorageController |
| Display a button for other players to send friend request if it is not viewing player's own profile | PlayerProfileEditAcitivity |
| Display a button for player to check their shared Scan history (code, geolocation) if it is not viewing player's own profile |  |
| Display a button for player to edit their username if it is viewing player's own profile  |  |
| Display a button for player to change their passwords if it is viewing player's own profile  |  |
| Display a button for player to check their current friends list if it is viewing player's own profile  |  |
| Display a button for player to check their stored code images if it is viewing player's own profile  |  |
| Display a button for player to delete their account if it is viewing player's own profile  |  |


### PlayerProfileEditAcitivity
| Responsibilities | Collaborators |
| --- | --- |
| Display the original values of player's account | PlayerDataStorageController |
| Validate any changes made to the player's data  |  |
| If the player confirms these changes, the changes should be sent to the PlayerDataStorageController |  |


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

### PlayerDataStorageController
| Responsibilities | Collaborators |
| --- | --- |
| Get a Player object that based on the data in PlayerDB | PlayerDB |
| Get a list of Player objects |  |
| Get and keep the unique user ID of every Player in the PlayerDB |  |
| Get and keep the most current username of every Player in the PlayerDB |  |
| Get and keep the most current password of every Player in the PlayerDB |  |
| Get and keep the most current total score of every Player in the PlayerDB |  |
| Get and keep the most current total # of codes scanned of every Player in the PlayerDB |  |
| Get and keep the most current list of current friends' ids of every Player in the PlayerDB |  |
| Get and keep the most current list of pointers to their own saved code images of every Player in the PlayerDB |  |
| Request PlayerDB to remove all of a player's data |  |
| Sort the documents in PlayerDB based on the ranking of their total score |  |
| Send the Player's data to PlayerProfileActivity to be displayed |  |
| Request to update PlayerDB info that is modified in PlayerProfileEditActivity |  |
| Update a Player object's value(s) |  |


### Player
| Responsibilities | Collaborators |
| --- | --- |
| Keep player's user ID |  |
| Keep player's username |  |
| Keep player's password |  |
| Keep player's total score |  |
| Keep player's total # of codes scanned |  |
| Keep player's global rank |  |
| Keep player's profile link |  |
| Keep player's list of current friends' ids |  |
| Keep player's list of pointers to their own saved code images |  |


### FriendListActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Display a list of all players' current friends, ordered by alphanumeric order of their usernames | PlayerDataStorageController |
| Display a scroller that allow player to scroll (or flip pages?) |  |
| Display a button that allows player to view their friend's profile |  |
| Display a button that allows Player to select and delete friends |  |
| Display a button that allows player to add another friend through ID |  |


### FriendListEditActivity
| Responsibilities | Collaborators |
| --- | --- |
| Update the FriendList on both sides | PlayerDataStorageController |
| Validate any changes made to the a player's friendlist |  |
| If the player confirms these changes, the changes should be sent to the PlayerDataStorageController |  |


# ActivityDirectory

### Login
| Responsibilities | Collaborators |
| --- | --- |
| Display a window to prompt player to log in to their account | PlayerDataController |
| Display a button for new player to sign up |  |
| Display a box for player to enter their id |  |
| Display a box for player to enter their password |  |
| Display a button for player to login |  |


### SignUp
| Responsibilities | Collaborators |
| --- | --- |
| Display a page to prompt player to register a new account | Player |
| Display a box for player to enter their username | PlayerDB |
| Display a box for player to enter their password (at least 6 characters) |  |
| Display a box for player to confirm their password |  |
| Display a checkmark if both passwords entered are the same, else a cross mark |  |
| Display a button to confirm information and sign up |  |
| Display a window to confirm sign up (?) |  |
| Create a new Player object and send it to PlayerDB to be stored |  |


### PlayMenuActivity 
| Responsibilities | Collaborators |
| --- | --- |
| Display a friend request accept window if a player receives a friend request | PlayerDataController |
| Display a menu of buttons of activities that player could choose from |  |
| Display a button for player to search other player |  |
| Display a button for the map of nearby scannable codes  |  |
| Display a button for the player to view their own profile |  |
| Display a button to open the camera to scan a code |  |
| Display a button to open the player's photo collection of saved scanned codes |  |
| Display a button to check global score rankings |  |

# Scanning and Codes 

### ScanActivity
| Responsibilities | Collaborators |
| --- | --- |
| Open user's camera | Code |
| Connect to the program that recognize the code |  |
| Recognize scannable code |  |
| Once detected, return and show user the score of that code and prompt user for a image and a geolocation |  |

### Code
| Responsibilities | Collaborators |
| --- | --- |
| Keep a string of information read from any types of scannable code |  |
| Calculate the score of a code |  |

### QRCode
| Responsibilities | Collaborators |
| --- | --- |
| Keep a string of information read from the QR code | Code |
| Calculate the score of a QR code |  |
| Record the hashed code |  |
| Record a pointer to the stored image |  |
| Generate and record a string presentation of the QR code  |  |
| Generate and record a name for the QR code |  |

### CodeDB
| Responsibilities | Collaborators |
| --- | --- |
| Create a new Code document with a unique code id string, type etc. in the Firebase Firestore database | Code |
| Once recorded, keep the values unchanged | CodeDataController |
| Store the values of a code in the Firebase Firestore database | CodeDBConnector |
| Delete a Code document in the Firebase Firestore database |  |


### CodeDBConnector
| Responsibilities | Collaborators |
| --- | --- |
| Connects to the Firebase Firestore database | CodeDB |


### CodeDataController
| Responsibilities | Collaborators |
| --- | --- |
| Get a new Code/QRCode object based on data from CodeDB | Code |
| Get and keep the code id string in the CodeDB | CodeDB |
| Get and keep the code visualization in the CodeDB | QRCode |
| Get and keep the code type in the CodeDB |  |
| Get and keep the code list of players discovered in the CodeDB |  |
| Get and keep the code name in the CodeDB |  |
| Get and keep the code geolocation in the CodeDB |  |
| Get and keep the code image in the CodeDB |  |
| Create a list of Code/QRCode based on geolocation/list_of_players requirement |  |


### CodeMapActivity
| Responsibilities | Collaborators |
| --- | --- |
| Connect to the Google map program and show the view | CodeDataController |
| Display pins of code locations recorded nearby |  |
| Allow user to click on pin and check the info of the code |  |


### SearchActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display in a new search page |  |
| Display a search box that allows user to type in username to search for other user |  |
| Display a button for user to start search |  |
| Display a list of searched results after clicking the search |  |


### GlobalScoreBoardActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display a list view of the ranking of players | PlayerDB |

### PinnedCodeActivity
| Responsibilities | Collaborators |
| --- | --- |
| Display the geolocation and picture of the code | PlayerDB |
| Display a button that allows player to write a comment |  |


