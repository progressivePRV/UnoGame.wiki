# **ChatRoom App**

1. ## **Login Screen**

### `Design`
<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/Login%20Screen.jpeg" width="200" height="395"><br>
[Login Screen](https://github.com/monesa-git/RideChatApp/blob/master/Images/Login%20Screen.jpeg)

As shown in the above screenshot, this is the login page where the user can login to his or her chatrooms.

1. Login Button

Clicking on the login button, the system validates the email and the password entered by the user in the edittext is right or wrong. If the validation is failed, an appropriate toast message is displayed to the user indicating that the validation is failed.

2. Sign Up Button

New Users can click on the Signup button to signup for Chatroom app. This Signup button opens a new activity which is explained in the second section.

3. Forgot Password Button

Clicking on Forgot Password Button, an email is sent to the user for resetting his or her password.

### `Implementation`

> * User can login from this screen by clicking on the Login Button.
> * Appropriate validations have been added for user email and password.
> * Implemented Authentication using the Firebase email or password authentication.
> * New users can click on the signup button and add their accounts.
> * If the user forgets his/her password, clicking on the forgot password will help them in resetting the password.

### `Data Design`
- For Login, the user requires to enter an email id that should be already registered(signup) with the App and a password. The app is using `Firebase Authentication` for Checking the combination of email id and password.

- For forgot password, App requires an email id from the user. The App is using `Firebase Authentication` under the hood. 

2. ## **Sign Up Screen**

### `Design`
<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/Sign%20Up%20Screen.jpeg" width="200" height="395"><br>
[Sign Up Screen](https://github.com/monesa-git/RideChatApp/blob/master/Images/Sign%20Up%20Screen.jpeg)

As shown in the above screenshot, this is the Sign up page where the user can add or create his or her own account.

1. Adding a Profile Picture

Users can add a profile picture to their account either by opening up the camera or from the gallery.

2. Sign Up Button

Clicking on the signup button, the system first validates if there are any duplicate emails. If so then an appropriate toast message is displayed. Validations like passwords and repeat passwords should be the same and no empty information is allowed were also checked.

### `Implementation`

> * User has to enter all the information asked on the screen to create an account.
> * Appropriate validations have been added for all the fields and password check.
> * Clicking on cancel will not create any user account.
> * User can select their profile picture either opening up the camera and clicking the picture or from their gallery.
> * Users' information have been stored in RealTime Database.

### `Data Design`
- on clicking the signup button app uses `Firebase Authentication` to add a new user with the combination of email-id and password and retrieves `unique id` from it. Now the app gets a bitmap from the user's selected profile image and stores it in `Firebase Storage` with the path as /Image/`unique id`. We choose this formate to name to give each user's profile image a unique and personal name. Afterward, the app retrieves downloadable URL of the stored user profile image, which is then bundled with the user's other information. At last, the app set `unique id` as a key and value as the user's information bundle in the `Firebase Realtime Database`.
> Note:- user password and image are not stored in the `Firebase Realtime Database`.
  
<img src="https://raw.githubusercontent.com/monesa-git/Advanced-Android-Projects/master/images/userInfo.PNG" width="700" height="350"><br>
[UserInfo in Realtime Database](../blob/master/images/userInfo.PNG)

## **Sidebar Activity**
- After signing-in or signing-up app will land on this page.
- This activity consists of 4 fragment container, the app will have 4 fragments in this container one at a time.
clicking on <img src="https://raw.githubusercontent.com/monesa-git/Advanced-Android-Projects/master/images/hamburger_menu.PNG" width="20" height="20"> (top left corner) you will see sidebar containing all four fragment name, clicking on which user can navigate to 
   - chatroom (default loaded fragment in the sidebar)
   - users
   - my profile
   - logout

<img src="https://raw.githubusercontent.com/monesa-git/Advanced-Android-Projects/master/images/side_bar.jpg" width="200" height="380"><be>
> Note: -clicking on logout will log user out of the application and app will start from `Login Screen`.

3. ## **ChatRoomList Screen**

### `Design`
<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/ChatRoomList.jpeg" width="200" height="395"><br>
[ChatRooms](.https://github.com/monesa-git/RideChatApp/blob/master/Images/ChatRoomList.jpeg)

As shown in the above screenshot link, there is a Create Chat Room Button and a Recycler view for the Chat Room List

1. Create Chat Room Button

Create Chat Room Button opens a new activity "Create ChatRoom" as shown in the below screenshot link. Here the user can enter the name of the new chat room and click on create. Once the users click on the create it will validate if the same chatroom is present in the firebase. If the same chat room name present in the firebase then it will throw an alert box asking for the user to change the name and then create it.

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/Create%20Chat%20Room.jpeg" width="200" height="395"><br>
[Create New Chat Room](https://github.com/monesa-git/RideChatApp/blob/master/Images/Create%20Chat%20Room.jpeg)

2. Recycler view for ChatRoom List

Displays the list of chatrooms available in the recycler view.

### `Implementation`

> * Once the user logs in then the ChatRoom opens up. 
> * A logged-in user can see the list of the current chatrooms in the system in the recycler view. 
> * A user can able to join a chat room from this screen.
> * A user can also create a new chatroom by clicking on the Create New Chat Room Button.
> * When the user clicks on the chat room, it means that the user is online in that chatroom and the list of online users are displayed in the chatroom screen.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection Name : ChatRoomList`
`Document : (ChatRoomName)`

Once the user clicks on Create in the Chat Room Create Activity, the Chat Room Name gets saved as a document under the collection ChatRoomList. The below screenshot shows the details of the collection and the documents in the Firebase.

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/ChatRoomFirestore.png" width="400" height="395"><br>
[ChatRoomFirestore](https://github.com/monesa-git/RideChatApp/blob/master/Images/ChatRoomFirestore.png) 

For Current Online Users

`Collection : ChatRoomList`
`Document : (ChatRoomName)`
`Collection : CurrentViewers`
`Document : (User ID)`

The current users will be saved in the above format. Once a user leaves the chat room the user information will be deleted from the CurrentViewers document. The below screenshot shows the details of the collection and the documents in the Firebase.

4. ## **ChatRooms Screen**

### `Design`

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/shared_location_inChat.png" width="200" height="395"><br>
[ChatRoomMessages](https://github.com/monesa-git/UnoGame/blob/master/Images/shared_location_inChat.png.jpg)

As shown in the above screenshot link, this section is for the users to see the messages, post a message, and see who is currently online and also like a message.

### `Implementation`

1. Once the logged-in user clicks on a ChatRoom. The selected ChatRoom opens up and the user can do the following as listed below
> * The user can read the messages posted by the other users
> * All messages will have the profile picture, name of the user who posted the message, message posted time, a like button for the message by default.
> * The user can like a message.
> * The user can view how many people have liked the message.
> * The user can post a new message
> * The user can delete a message if it was posted by the user
> * The user can go to the request ride activity by clicking on the car button. 
> * The user can view a list of online users in that chatroom as shown in the image below.
> * The user can click on the Uno game button to play Uno game with other players
> * The user can click on the live location to share his live location to other users. 

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/shared_location_inChat.png" width="200" height="395"><br>
[Current Viewers](https://github.com/monesa-git/UnoGame/blob/master/Images/shared_location_inChat.png)

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : (ChatRoomName)`
`Collection : Messages`
`Document : (userid + messagetime)`

As mentioned above the messages are stored in the Messages collection with a document ID that comprises userid + messagetime. We have followed this approach because we need to track how many users have liked the message and update the field accordingly. ChatMessageDetails class is used for saving all the details related to the messages. The below screenshot displays the details of the collection and the documents and the fields associated with it.

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/MessageDetailsFirestore.png" width="600" height="395"><br>
[ChatRoomMessagesFirestore](https://github.com/monesa-git/RideChatApp/blob/master/Images/MessageDetailsFirestore.png)

Once the user presses the live location a message is sent to all the users in the chatroom. When any other user presses click to view my location then a new activity is opened up and the user can view the sent user location on the map. The screenshot below displays the shared location of the user.

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/share_my_location.png" width="200" height="395"><br>
[SharedLocation](https://github.com/monesa-git/UnoGame/blob/master/Images/share_my_location.png)
 

5. ## **Request Ride Activity**

### `Design`

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/riderrreques.jpeg" width="200" height="395"><br>
[Request Ride](https://github.com/monesa-git/RideChatApp/blob/master/Images/riderrreques.jpeg)

As shown in the above screenshot link, this screen is for the users to request a ride.

### `Implementation`

1. Once the user clicks on the car icon in the chatroom page the user will be directed to the request ride activity. Here
> * The user can enter the from and to a location using the google autocomplete feature.
> * Clicking on the send ride request will send a request to all the users(drivers) present in the chatroom activity.
> * A listener is implemented for the collection Request Rides where the drivers in the chatroom are constantly listening.
> * After 30 seconds the drivers who have accepted the request will be listed in the driver list activity.
> * Once a user requests a ride a requested ride collection will be created as explained in the data design part and the ride status in the collection will be REQUESTED. The drivers in the chatroom activity will be listening for the REQUESTED status and they would be automatically redirected to the driver maps activity.

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/listofdrivers.jpeg" width="200" height="395"><br>
[Drivers list](https://github.com/monesa-git/RideChatApp/blob/master/Images/listofdrivers.jpeg)

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : (ChatRoomName)`
`Collection : Requested Rides`
`Document : (requested user id)`


As mentioned above the requested rides are stored in the Requested rides users collection with a document ID that comprises usersId. Each requested ride user will have the rider id, rider location, driver id, driver location, drivers list(who has accepted the riders request), drop off location (their lat and long values), pick up location(their lat and long values), ride status, riderName, toLocation, fromLocation


<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png" width="600" height="395"><br>
[Request Ride design](https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png)

6. ## **Driver Maps Activity**

### `Design`

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/polylinedriver.jpeg" width="200" height="395"><br>
[ChatRoomMessages](https://github.com/monesa-git/RideChatApp/blob/master/Images/polylinedriver.jpeg)

As shown in the above screenshot link, this screen is for the users to request a ride.

### `Implementation`

1. This screen will be displayed for all the users present in the same chatroom as that of the riders.
> * Driver can see his own location, rider location, and the drop location in the map.
> * The name of the rider and the from and two location information are displayed in the screen.
> * Driver can select yes to accept the ride. Once the driver selects yes he will be waiting for 30 seconds to get a response from the rider. If he gets a response then the ride will start. If no then the ride is rejected and the driver goes bact to the chatroom Activity.
> * If the Driver selects no, the driver will get added to the list of cancelled drivers and he will no longer get the same request.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : (ChatRoomName)`
`Collection : Requested Rides`
`Document : (requested user id)`


As mentioned above the requested rides are stored in the Requested rides users collection with a document ID that comprises usersId. Each requested ride user will have the rider id, rider location, driver id, driver location, drivers list(who has accepted the riders request), drop off location (their lat and long values), pick up location(their lat and long values), ride status, riderName, toLocation, fromLocation


<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png" width="600" height="395"><br>
[Request Rides design](https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png)

7. ## **Ride Activty**

### `Design`

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/rideriderdriver.jpeg" width="200" height="395"><br>
[Ride Activity](https://github.com/monesa-git/RideChatApp/blob/master/Images/rideriderdriver.jpeg)

As shown in the above screenshot link, this screen is for the users when they are in riding.

### `Implementation`

1. Once the rider and the driver are confirmed after getting the driver location the ride will start. Both the driver and the rider will be in this activity.
> * The driver location is constantly updated on the map. Both the rider and the driver can see the driver's updated location.
> * If the rider or driver presses the back button then the ride will get cancelled and it will get deleted from the firebase.
> * If the ride is successfully completed then the ride is added to the previous rides and both the rider and the driver will be moved back to the chatroom.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : (ChatRoomName)`
`Collection : Requested Rides`
`Document : (requested user id)`


As mentioned above the requested rides are stored in the Requested rides users collection with a document ID that comprises usersId. Each requested ride user will have the rider id, rider location, driver id, driver location, drivers list(who has accepted the riders request), drop off location (their lat and long values), pick up location(their lat and long values), ride status, riderName, toLocation, fromLocation. The driver location are constantly updated here in the driver location field in the firebase.


<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png" width="600" height="395"><br>
[Request Rides Design](https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png)

8. ## **Previous rides**

### `Design`

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/Previousrides.jpeg" width="200" height="395"><br>
[Previous Rides](https://github.com/monesa-git/RideChatApp/blob/master/Images/Previousrides.jpeg)

As shown in the above screenshot link, this screen is for the users to request a ride.

### `Implementation`

1. Once the ride is completed then the ride will be deleted from the Request Rides and it will be saved in the previous ride history in the firebase.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : Users`
`Collection : (User Id)`
`Document : Previous Rides`
`Collection : (Rider Id)`
`Document : Ride Information`


<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png" width="600" height="395"><br>
[ChatRoomMessagesFirestore](https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png)

9. ## **Load Game**

### `Design`

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/load_game_act.jpg" width="200" height="395"><br>
[Start Game](https://github.com/monesa-git/UnoGame/blob/master/Images/load_game_act.jpg)

As shown in the above screenshot link, this screen is for the users when they request to play the Uno game. This screen comes up when the user clicks on the Uno game button in the ChatRoom Activity. This screen consists of a Start button. Clicking on the Start button will send a request to all the users who are available in the Chat Room. 

### `Implementation`

1. The user can send a game request to the other users who are currently online in that chatroom by click on the Start Button.
2. If no user has accepted the request within 30 seconds then the game is canceled and the requested user goes back to the Chat Room page.
3. Clicking on the Start game, create a RequestGameCollection in the firestore with lots of fields which is explained in the data design.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : Uno Game`
`Collection : (Requested User Id)`

Document ID : The document ID of the requested player user ID. As all the user id values are unique for each users we have taken the requested player id as our document ID.
Deck Cards: Deck cards filed has all the cards available in the deck.
discard cards: when the player throws a card, that card will be move to discard cards, so when the deck cards are empty then the discard cards will be shuffled and those cards are put into the Deck Cards.
game state: The following values are the game state
1) REQUESTED - when a user request for the game the state of the game is REQUESTED. So the other users listening for the game state will get a notification if they see a REQUESTED state.
2) IN_PROGRESS - When two players are playing the game then the state is IN_PROGRESS, which means the game is still going on.

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/GameInProgressDesign.png" width="600" height="395"><br>
[Player In Progress design](https://github.com/monesa-git/UnoGame/blob/master/Images/GameInProgressDesign.png)

3) COMPLETED - If player 1 wins the game appropriate toast message is sent to the other player and the player 1 will update the game state as completed and the player 2 who is listening to this state will know that the player 1 has won and both the players will go back to the chat room activity page.

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/GameCompletedDesign.png"><br>
[Game Completed](https://github.com/monesa-git/UnoGame/blob/master/Images/GameCompletedDesign.png)

4) PLAYER1_GAVEUP - If the payer 1 has given up then player 1 will update the firestore with game state of PLAYER1_GAVEUP and the player 2 who is listening to it will know that he/she has won the game. The game is now ended and both the players will go back to the chatRoom. This state can happen in two scenarios, one is when the player presses the back button and the game state changes or the player is not moving for 1 min and the game state changes.

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/PlayerGaveUp.png" width="600" height="395"><br>
[Player Gave Up design](https://github.com/monesa-git/UnoGame/blob/master/Images/PlayerGaveUp.png)

5) PLAYER2_GAVEUP -  If the payer 2 has given up then player 2 will update the firestore with game state of PLAYER2_GAVEUP and the player 1 who is listening to it will know that he/she has won the game. The game is now ended and both the players will go back to the chatRoom.This state can happen in two scenarios, one is when the player presses the back button and the game state changes or the player is not moving for 1 min and the game state changes.
player1_cards - The cards that are currently present with the player 1
player1_id - The id of the player 1
player1_name - The name of the player 1
player2_cards - The cards that are currently present with the player 2
player2_id - The id of the player 2
player2_name - The name of the player 2
plusfourcurrentcolor - This field saves the state of the card color when a +4 special card is thrown. When a player throws a +4 special card then the player is allowed to pick any color and say that from this state the card color will be yellow or red or green or blue no matter what the previous color was.
rejected players - The rejected players field stores the players who has rejected the request so that the player will no get request again and again.
turn - turn indicates who has to play now.

10. ## **Response Game Screen**

### `Design`

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/game_request_act.jpg" width="200" height="395"><br>
[Response Game Screen](https://github.com/monesa-git/UnoGame/blob/master/Images/game_request_act.jpg)

As shown in the above screenshot link, this screen is for the users who are currently online in a chatroom and the other player have requested the game. 

### `Implementation`

1. The user can click on yes to start a game with the requested player.
2. The user can click on no to delete the request. Clicking on no will add the player in the rejected players so that when the player goes back to the chat room screen the request will not be shown again.
3. If the user haven't pressed yes or no in the screen for 30 seconds, it will considered as rejected and the player will go back to the chatroom screen.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : Uno Game`
`Collection : (Requested User Id)`

<img src="https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png" width="600" height="395"><br>
[ChatRoomMessagesFirestore](https://github.com/monesa-git/RideChatApp/blob/master/Images/reqridedesign.png)

Document ID, discard cards, game state, player1_cards, player1_id, player1_name, player2_cards, player2_id , player2_name, plusfourcurrentcolor,rejected players, turn are the fields in the firebase. Once the player accepts the all the details of the payer 2 will get updated in the firebase and the game state will be changed to IN_PROGRESS

11. ## **Player1/2 Game Screen**

### `Design`

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/game_start.jpg" width="200" height="395"><br>
[Player 1/2 Game Screen](https://github.com/monesa-git/UnoGame/blob/master/Images/game_start.jpg)

As shown in the above screenshot link, this screen is for the players who are currently in the game. Only two players are allowed in the game

### `Implementation`

1. The players card are displayed in the bottom in the recycler view. The player should pick the appropriate card and then the other player turn begins.
2. Each player has 1 min of the time to make their own move. If he/she did not play for a minute then the game will be done and the other player wins. If the time is less than 15 seconds then the text will be indicated in red card.
3. The player turn is indicated with green text name. if it is player1's turn then the player 1 name is indicated in green text.
4. The user has an option of give up by clicking on the back button of the app.
5. The game is played in real time.

### `Data Design`

We have used Google Firestore as our Database. The name of our project in the Firestore is ChatApp.
`Collection : ChatRoomList`
`Document : Uno Game`
`Collection : (Requested User Id)`

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/GameCompletedDesign.png"><br>
[Game Completed](https://github.com/monesa-git/UnoGame/blob/master/Images/GameCompletedDesign.png)

Document ID, discard cards, game state, player1_cards, player1_id, player1_name, player2_cards, player2_id , player2_name, plusfourcurrentcolor,rejected players, turn are the fields in the firebase. 

Rules of the game:
1.	Player 1 will be the user who pressed the start game and player 2 will be the user who said yes to game request. 
2.	From the start of the game there will be a flipped card in middle, this will be top card for the first player, after that any last played card will be the top card
3.	Always player 1 will play first.
4.	Player can only play a card with the same color or same number.
Exception: draw 4 can be played on any card, color, or number does not matter.
5.	If the player does not have any playable card player needs to pick a card from the deck. If still player does not have any playable card, the player can skip the turn.
Note: picking up a card will give the player 1 minute again. 
6.	Each player gets 1 minute to play his/her turn. There will be a countdown timer on the top.
Note: if the player does not play his turn game will end showing game over because of inactivity.
7.	Each player can only take one card from the deck per turn. 
Exception: in the case of draw 4, 4 cards will be given to the user. If after taking a card still player does not have any playable card, the player can skip his turn.

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/select_color_alert.jpg" width="200" height="395"><br>
[Skip 4 color pic card](https://github.com/monesa-git/UnoGame/blob/master/Images/select_color_alert.jpg)

8.	There are two special cards in-game:
•	Skip card: it can be played if the color of the skip and the top card is the same or it can be played if there is a skip card on the top. Using skip will give the current player to skip the next player turn which in return will give the current player a new turn.

<img src="https://github.com/monesa-git/UnoGame/blob/master/Images/skip_card_played.jpg" width="200" height="395"><be>
[Skip card](https://github.com/monesa-git/UnoGame/blob/master/Images/skip_card_played.jpg)

•	Draw-4: it can be played on any turn. Using this card will give the next player 4 new cards.
9.	Any player to play all self-owned(in hand) cards will win.

12. ## **Users**

### `Design`

<img src="https://raw.githubusercontent.com/monesa-git/Advanced-Android-Projects/master/images/Screenshot_20200915-193017_My%20Application.jpg" width="200" height="385"> ===click on user name===><img src="https://raw.githubusercontent.com/monesa-git/Advanced-Android-Projects/7a750b70645f67b97ad3391f717feb3286bbecae/images/Screenshot_20200915-193857_My%20Application.jpg" width="200" height="385"><br>
[Users](../blob/master/images/Screenshot_20200915-193017_My%20Application.jpg)

### `Implementation`
- when a user lands on this `Users` page the app get information of every user registered with this app form `Firebase Realtime Database`. After getting the information app loads profile images and user names of users using recycler view in a fragment.
- on clicking any of the user name app will show information of that user.


13. ## **My Profile**

### `Design`

<img src="https://raw.githubusercontent.com/monesa-git/Advanced-Android-Projects/7a750b70645f67b97ad3391f717feb3286bbecae/images/Screenshot_20200915-193813_My%20Application.jpg" width="200" height="385">==on clicking edit button=><img src="https://raw.githubusercontent.com/monesa-git/Advanced-Android-Projects/7a750b70645f67b97ad3391f717feb3286bbecae/images/Screenshot_20200915-193829_My%20Application.jpg" width="200" height="385"><br>
[My Profile](../blob/master/images/Screenshot_20200915-193813_My%20Application.jpg)

### `Implementation`
- when a user lands on `My Profile` user can see his/her self provided information.
- on clicking edit profile user will have the option to change:
   - first name
   - last name
   - gender
   - city
   - profile Image
- on clicking edit profile the app will update values in `Firebase Realtime Database`.
- If a user also changes the profile image, the app will get the new bitmap of the profile image and store in `Firebase Storage`. After storing the image the app will get a downloadable URL of that image and add it to the `Firebase Realtime Database`.

14. ## **External Links**
**_Source code_**
https://github.com/monesa-git/UnoGame/tree/master/ChatApp

**_Youtube Video_**
https://youtu.be/PITvkhLyaCU

**_User experience Design Link_**
https://xd.adobe.com/view/aa2ef7ed-6074-43a7-aa6c-890f69f41fa0-ff7d/
