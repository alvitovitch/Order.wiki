# MVP List

Order is a clone of Discord - a free chat app used by people to make and join servers, chat with friends, and make new connections

## 1) Hosting on Heroku [0.5 Days]

## 2) Splash and Authentication [2 Days]
* if not logged in, will land on home page
  * page will have options to download or open in browser
  * information about Order
* login page will have:
  * option to sign in
  * option to register
  * option to reset password
* Page will have a demo user to log in with
* If invalid information is provided during the Sign In/Sign Up phase appropriate error messages will pop up
  * "This field is required" || "Login or password is invalid"
* If the user logs out at anytime or their session becomes invalid they are redirected to the login page
* When logged in users will be able to update their username/password/email

## 3) Servers [3 days]
* users will be able to create servers
* users will be able to invite others to join their servers
* the creator/admin of the server will be able to delete the server
* the creator/admin of the server will be able to ban users from the server
* BONUS: the creator/admin will be able to assign roles to server members
* BONUS: the creator/admin will be able to assign nicknames to server members (members can give themselves nicknames in the server)

## 4) Channels within servers [2 Days]
* Server creators/admins will be able to make chat channels within a server
* Server creators/admins will be able to delete chat channels within a server
* Server state will be saved between sessions
* BONUS: Servers creators/admins can limit who sees what channels based off of membership/roles



## 5) Live Chat [2 Days]
* members will be able to send messages in server channels
* server channels will update live when new messages are added
* messages will be text
    * BONUS: emoji, or image
* messages will have the time sent included
* BONUS: members will be able to react to messages using emojis
* BONUS: members will be able to reply to a message and have that message embedded in their reply
* BONUS: messages will be editable by the member who created it and the edit history can be made visible

## 6) Direct Messaging via private servers/user interactions [2 days]
* members will be able to directly message other members
* members will be able to friend other members
* members will be able to block other members


## 7) Production README [0.5 Days]


## Bonus Functionality
* Alter User Settings
  * Users will be able to alter the page's appearance via settings page
    * Settings page will be comprised of many tabs 
    * User will be able to select text size, text-spacing, and light/dark themes
* Sending Media in Chat
  * Users will be able to send media in their messages
    * Users will be able to send emojis or upload gifs in chat
* Alternative Login 
  * Users who are logged in on their phone have the option to sign in via scanning a qr code
* Voice channels in servers
  * Users will be able to join voice channels inside a server
  * Users should be able to talk to one another with little to no delay