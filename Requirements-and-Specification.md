## ****Document Revision History****

```
Rev. 1.0 2022-10-05 - initial version
Rev. 1.1 2022-10-13 - Sprint 1 final version
Rev. 2.0 2022-11-11 - Sprint 3 updated version.
Rev. 3.0 2022-11-26 - Sprint 4 updated version.
Rev. 4.0 2022-12-08 - Sprint 5 updated version (final version).
```
## ****Project Abstract****

The process of reaching out and connecting to new connections can be time-consuming and inefficient. For example, for emerging startups of small sizes are especially vulnerable to the risks of recruiting someone that does not fit, or that is underqualified. 

With LinkLink, you can search and reach out to trustworthy and verified personnel - guaranteed by a direct mutual connection. In particular, in LinkLink, we limit the maximum number of connections a user can maintain - hence you are guaranteed to have 

1. A reliable connection
2. A limited number of candidates to review

You can freely explore the connections by browsing through our pleasing UI that visualizes the connections using graph, or by searching the users through tags that describe their professions.

Once you discover a competent candidate, reach out to the user using our built-in messenger system that is lean and convenient. Chat with the user, exchange contacts and talk more about recruitment if you are interested.

To fully utilize LinkLink, make sure to manage your connections well. Invite your trusted colleagues to populate the LinkLink ecosystem! Faithfully describe their qualities and traits by selecting appropriate hashtags LinkLink provides, so others can efficiently find someone they are interested in.

## ****Customer****

We target groups of people sharing a common denominator and background and looking for new and reliable connections with other people. 

For the purpose of this project, we focus our development for recruiting, for example for startups, but this app can be utilized for other purposes, such as recruiting club members or study members, coffee-chats, or any interesting side projects. Regardless, our target group must shares a common denominator.

## ****Competitive Landscape****

There are tons of social networking services each fine-tuned for their own purposes. For example, Facebook targets users who want to keep up with their everyday friends, while LinkedIn specifically targets users who want to engage with their professional networks for career development. In South Korea, there are some social networking services like Naver Band, which facilitates group communication. In particular, Naver Band is useful since its service is connected to users’ Naver accounts, which are connected to many convenient features provided by Naver.

Our product, LinkLink, is different in the sense that we limit the browsing process only to the users that share a mutual connection - that is, one cannot search an arbitrary user. Hence, the connections one user maintains determine the new connections the user will see. Therefore, all users will be motivated to maintain only the most entrusted colleagues. This also leads to another positive side effect - a user is exposed to at most n(n-1) connections, where n is the number of maximum connections a single user can maintain. This functionality separates LinkLink from other social networking services, and will serve as a compact source for reliable networking.
<p align="center">
<img width="641" alt="competitor analysis" src="https://user-images.githubusercontent.com/59333353/195507341-9b183e19-6669-4190-b9d5-6ef250a679a8.png">
<br>
<em>
Fig.1 - Qualitative Analysis of Competing Services
</em>
</p>

### Terminologies
Defining some terminologies used in the user story:
- **1-chon**- users who are connected directly
- **2-chon**- users connected through a mutual friend(1-chon)
- **overflow** - when a user with maximum number of 1-chon connections send or receive a new 1-chon connection request
## ****User Story****

### Authentication
- **Feature**: Sign up manually - `POST` - `<Sprint2>`
    - Actor: 
        - (Not registered) User
    - Precondition: 
        - User is not registered to the service, i.e. has no account
    - Trigger: 
        - User from the login page clicks on the sign up button
    - Scenario:
        - A user who has not registered accesses our service manually   
        - The user clicks on the sign up page which displays a form containing name, email, username, DOB and password.
        - The user fills out all the forms and clicks the sign up button.
        - Then a verification email should be sent to the entered email address with an alert, and the user should be redirected to the login page.
        - Once the email is verified, the sign up information should be posted
    - Exception:
        - When the user inputs an email address or username already in use, alert the user with appropriate error message like "Username is already taken" and display the sign up page again
        - When the user has not filled out some parts of the form, display an appropriate error message in red color, below the form and stay in the sign up page.
        - When the user does not verify the email and tries to login, display an error message with "You have not yet verified your email address."
    - Update:
        - (11/11): Completed.


- **Feature**: Sign up with invitation - `POST` - `<Sprint4>`
    - Actor:
        - (Not registered) User
    - Precondition:
        - User is not registered to the service, i.e. has no account
        - User received an invitation from another user
    - Trigger:
        - User clicks on the invitation link and is redirected to the login page
    - Scenario:
        - A user who has not registered accesses our service through an invite from an existing user
        - The user clicks on the sign up page which displays a form containing name, email, username, DOB and password.
        - The user fills out all the forms and clicks the sign up button.
        - Then a verification email should be sent to the entered email address with an alert, and the user should be redirected to the login page.
        - Once the email is verified, the sign up information should be posted
        - 1-chon connection with the user who invited the user is established with an alert.
    - Exception:
        - When the user inputs an email address or username already in use, alert the user with appropriate error message like "Username is already taken" and display the sign up page again
        - When the user has not filled out some parts of the form, display an appropriate error message in red color, below the form and stay in the sign up page.
        - When the user does not verify the email and tries to login, display an error message with "You have not yet verified your email address."
        - When the user who invited the user has maximum number of connections, alert the user "The user has reached maximum number of connections"
    - Update:
        - (12/09) Completed.

- **Feature**: Login - `POST` - `<Sprint2>`
    - Actor:
        - (Logged out) User
    - Precondition:
        - User is registered to the service, i.e. already has an account
    - Trigger:
        - User accesses LinkLink, enters email and password (both have to be non-empty) and clicks the login button
    - Scenario:
        - A user who has an account but is not logged in accesses LinkLink and is redirected to the login page, and the login tab is displayed
        - When the user fills in the email and password, and click the login button, authenticate and verify whether the email and password are valid
        - If the email and password are invalid, send an error message and show the login tab again.
        - If the email and password are valid, redirect the user to the main page.
    - Exception:
        - User inserts wrong email or password, including empty string
        - Show the user a prompt with an error message
    - Acceptance Test:
        - Given the entered email and password are not empty strings,
        - When the user clicks the "Log In" button,
        - Then the user should see "Login Successful" and,
            - be redirected to the main page (if already created the user profile)
            - be redirected to the "Create Profile" page (if not created the user profile yet)
        - When the user clicks somewhere other than the login tab, nothing happens
    - Update:
        - (11/11): Completed.

- **Feature**: Find Forgotten Email or Password - `GET` - `<Sprint4>`
    - Actor:
        - (Logged out) User
    - Precondition:
        - User is registered to the service, i.e. already has an account
        - User has forgotten the email or password
    - Trigger:
        - User clicks on the "Forgot Account?" button in the login page
    - Scenario:
        - A user who has forgotten their email or password clicks on the "Forgot Account?" button
        - Then the user is directed to the forgot account page.
        - The user can click "Find Email" or "Find Password" button.
        - When the user clicks on "Find Email", an input form with "Enter Nickname" pops up, where the user can enter the nickname and click on the "Find Email" button to find the email.
        - When the user clicks on "Find Password", a text form with "the temporary password has been sent to {email}" pops up and the user can check their email to view the temporary password.
    - Exception:
        - The user inserts an invalid user nickname.
        - Then a prompt with appropriate error message like "Invalid Nickname" should pop up, and the user stays in the Forgot Account page
    - Acceptance Test:
        - Given the user has entered a valid username
        - When the user clicks on the "Find ID" or "Find Password" button, respectively,
        - Then the user should either see the ID(email) or receive an email containing the temporary password, respectively.
    - Update:
        - (12/09) Completed.


- **Feature**: Reset Password - `POST` - `<Sprint4>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - User is registered to the service, i.e. already has an account
        - User has received a temporary password email from "Find Password" page
    - Trigger:
        - User wants to change their password.
    - Scenario:
        - User who receives the temporary password comes back to LinkLink and logs in.
        - Or the user wants to change the password for any reason.
        - User accesses the password reset page, and the user enters 1. previous password, 2. a new password twice.
        - If the (previous password is correct) AND (two new passwords match), a prompt with the message "Password Successfully Updated" appears and the user is redirected to the main page.
    - Exception:
        - When the previous password is incorrect, display a message under the input form saying "The previous password is incorrect" and disable the reset password button.
        - When the two passwords do not match, display a message under the input form saying "The two passwords do not match" and disable the reset password button.
    - Acceptance Test:
        - Given the user has inputted correct previous password AND consistent new passwords
        - The user clicks "Change password" button
        - Then the password is updated and the user is redirected to the main page
    - Update:
        - (12/09) Completed.


### Profile
- **Feature**: Create Profile - `POST` - `<Sprint2>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - User is a new comer (recently signed up) who has not created the user profile yet
    - Trigger:
        - User clicks on the "Create Profile" button
    - Scenario
        - User automatically be redirected to "Create Profile" page right after signing up
        - User sets his profile image, major, skill tags, related websites, and introduction
        - After filling out the required fields, the user clicks on the "Create Profile" button
    - Exception:
        - User clicks on the "Create Profile" button while not filling out required fields
            - Display an appropriate error message, in red color, below the form and stay in the page.
    - Acceptance Test:
        - Given the user filled out the required fields to create the profile
        - When the user clicks on the "Create Profile" button
        - Then the user should see "Your profile has been created"
    - Update:
        - (11/11): Completed in `<Sprint3>`, but to be rolled back due to design changes.
        - (12/09): Completed.

- **Feature**: Edit Profile - `PUT` - `<Sprint4>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - User already created the user profile
        - User clicked on the "Edit Profile" button on the user’s own profile page
    - Trigger:
        - User clicks on the "Edit Profile" button
    - Scenario
        - User clicked on the "Edit Profile" button on the user’s own profile page
        - User edits his profile image, major, skill tags, related websites, and introduction
        - After filling out the required fields, the user clicks on the "Change Profile" button
    - Exception:
        - User clicks on the "Change Profile" button while not filling out required fields
            - Display an appropriate error message, in red color, below the form and stay in the page.
    - Acceptance Test:
        - Given the user filled out the required fields to edit the profile
        - When the user clicks on the "Change Profile" button
        - Then the user should see "Your profile has been changed(updated?)"
    - Update:
        - (11/26): Completed.

- **Feature**: View Other User's Profile - `GET` - `<Sprint2,3>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - The other user is user’s "1-chon" or "2-chon"
    - Trigger:
        - User clicks on the other user’s profile image and clicks on the "See Profile" button
    - Scenario:
        - User wants to view an other user’s profile
        - User clicks on the other user’s profile image
        - And then user clicks on the "See Profile" button
        - User can find the other user’s information(name, major, skill tags, related websites, introduction)
        - User can also find the personal traits evaluation of the other user from his/her friends
        - User can also find a bar graph which shows the skill tags distribution of the other user’s friends
    - Exceptions:
        - The other user is no longer "1-chon" or "2-chon" of the user (due to the change of friend network)
            - Display an error message "You can’t access this user’s profile. Check your friend network." and redirect to the main page
    - Acceptance Test:
        - Given the user clicks on the other user’s profile image
        - When the user clicks on the "See Profile" button
        - Then the user should see the other user’s profile page (consisting of his/her name, major, skill tags, related websites, introduction, evaluation from his/her friends, and skill tags distribution of his/her friends)
    - Update:
        - (11/11): Pushed back to `<Sprint4>` as Create Profile page was pushed back.
        - (11/26): Completed.

### Friend Request
- **Feature**: Accept a friend invitation (In-app only) - `POST` - `<Sprint3>`
    - Actor
        - (Logged in) User
    - Precondition:
        - The user has to be logged in
        - The user has opened the friend notification list or The friend requester appears in the user’s friend search list
    - Trigger: The user clicks "Accept" button of a friend request
    - Scenario:
        - A-1) The user sees that there is a new notification through the notification icon in the navigation bar
        - A-2) The user clicks the notification icon
        - A-3) A list of new friend requests are shown in a popup. Each row is consisted of the friend requester’s photo, name and "Accept" button
        - A-4) The user clicks "Accept"
        
        - B-1) The user goes the the search user page
        - B-2) The user types in a search keyword (related to the requester)
        - B-3) The friend requester’s info is shown on the search result list. Each row is consisted of the friend requester’s photo, name, interests and "Accept" button
        - B-4) The user clicks "Accept"
    - Exception:
        - 1) The user(requestee) already has 10 friends
        - 2) The other user(requestor) already has 10 friends
        - Response to exception) The user(requestee) is shown an alert that the other user(requestor) has too many friends and thus a connection cannot be created
    - Acceptance Test:
        - Given that the both the user(requestee) and the other user(requestor) have at least one seat left for another friend
        - When the user clicks ‘Accept’ Button on a friend request row
        - Then the user should see "You are now friends with {name}" and the graph visualization and friend connections for both users are updated
    - Update:
        - (11/11): Pushed back to `<Sprint4>` as Check Friend Requests feature was recently completed, and is a dependence on this feature.
        - (11/26): Completed.

- **Feature**: Check Friend Requests - `GET` - `<Sprint3>`
    - Actor
        - (Logged in) User
    - Precondition:
        - The user has to be logged in
        - The user has received some friend requests and has not accepted them
    - Trigger: The user clicks the notification icon in the navigation bar
    - Scenario:
        - 1) The user sees a red button on the left top of the notification icon
        - 2) The user clicks the notification icon
        - 3) A popup with the list of new friend requests appear
    - Exception: None
    - Acceptance Test:
        - Given that the user has some new friend requests
        - When the user clicks the notification icon in the navigation bar
        - Then the user is shown the list of new friend requests
    - Update:
        - (11/11): Completed.

- **Feature**: Send Friend Request in App - `POST` - `<Sprint3>`
    - Actor
        - (Logged in) User
    - Precondition:
        - The user has to be logged in
        - The user currently has at least one seat for an additional friend
        - The friend request between the user and the other user is is not in "PENDING" stage - i.e. the request already has been sent.
    - Trigger:
        - The user clicks ‘Add friend’ button
    - Scenario:
        - A-1) The user goes to the friend search page
        - A-2) The user types in a search keyword in the search bar
        - A-3) 2-chon friends are shown in the search result. Each row is consisted of the user photo, name, interests, and ‘Add Friend’ button
        - A-4) The user clicks "Add Friend" button
        - A-5) The user should see an alert of "Friend request has been sent!" - P.S.(Even though the other user has no more seat left for another friend, still the request can be sent! Error happens only when the other user(requestee) tries to accept the request)

        - B-1) The user is in the profile page of an 2-chon related friend
        - B-2) The user clicks ‘Add Friend` button
    - Exception:
        - The user(trying to add friend) has 10 friends
        - Response to exception) The user(trying to add friend) is shown "You have too many friends"
    - Acceptance Test:
        - Given that the user and the other user is not any "PENDING" friend request status and the user currently does not have 10 friends
        - When the user clicks "Add friend" Button
        - Then the user should see "Friend request has been sent"
    - Update:
        - (11/11): Pushed back to `<Sprint4>`: all friend request related work to be completed in `<Sprint4>`;
        - (11/26): Completed.

- **Feature**: Copy Friend Request Link - `GET` - `<Sprint3>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - The user has to be logged in
    - Trigger:
        - The user clicks copy friend invite link button in the left sidebar of the index page
    - Scenario:
        - 1) The user is in the visual network graph page(index page)
        - 2) The user clicks the ‘Invite friend’ button that is at the bottom of the left sidebar
    - Exception: None
    - Acceptance Test:
        - Given that the user is in the index page
        - When the user clicks the ‘Invite friend’ buttons
        - Then the user is notified that a invite friend link has been copied and that the user should send it to the other person
    - Update:
        - (11/11): Pushed back to `<Sprint4>`: all friend request related work to be completed in `<Sprint4>`;
        - (12/09): Completed.

- **Feature**: Decline Friend Request - `PUT` - `<Sprint3>`
    - Actor
        - (Logged in) User
    - Precondition
        - The user has to be logged in
        - The user should have unaccepted friend requests
    - Trigger:
        - The user clicks ‘x’ button on the friend request
    - Scenario:
        - 1) The user opens the notification icon in the navigation bar
        - 2) The user is shown a list of unaccepted friend requests
        - 3) The user clicks ‘x’ button of a friend request
    - Exception: None
    - Acceptance Test:
        - Given that the user has an unaccepted friend request
        - When the user clicks ‘x’ button of that friend request
        - Then the friend request is deleted and the pending state from the sender is updated(removed)
    - Update:
        - (11/11): Pushed back to `<Sprint4>`: all friend request related work to be completed in `<Sprint4>`;
        - (11/26) Completed.

- **Feature**: Add Friend through Friend Invite - `PUT` - `<Sprint3>`
    - Actor
        - (Logged out) User
    - Precondition:
        - The user has already registered to the app
        - The user should not be in friend relationship with the other user
        - There should be no friend request between the user and the other user
    - Trigger:
        - The user clicks a friend invite url
    - Scenario:
        - 1) The user clicks a friend invite url
        - 2) The users’ info is checked with browser session cookie (automatically logs in)
        - 3) The user enters the app with a query in url
        - 4) The friend request is automatically added to the user
        - 5) The user is notified that there is a new friend request added by a url
    - Exception:
        - The friend invite url is not valid (=there is no such user - for example the user unregistered)
        - There is already a friend request between the user and the other user
        - Response to Exception)
            1. The user is notified that there is no such user 
            2. The user is notified that there is already a friend request between the two users
    - Acceptance Test:
        - Given that the user has no friend relationship with the user and that there is no friend request between the users
        - When the (already registered) user opens a friend invite url
        - Then the user is notified that a new friend request has been added through an invite url
    - Update:
        - (11/11): Pushed back to `<Sprint4>`: all friend request related work to be completed in `<Sprint4>`;

### Manage Friends
- **Feature**: View my Friends(1-chon, 2-chon) List Sidebar- `GET` - `<Sprint3>`
    - Actor
        - (Logged in) User
    - Precondition
        - The user has to be logged in
        - The user has to have at least one 1-chon.
    - Trigger:
        - The user is in the index page. friends() list sidebar is shown in both the sidebar and the visual graph.
    - Scenario:
        - The user opens index page
        - The friends list can be seen in both sidebar and visual graph
    - Exception: None
    - Acceptance Test:
        - Given that the user has at least one 1-chon
        - When the user is in the index page
        - The sidebar and the visual graph is filled with the users friends
    - Update:
        - (11/11): Completed.

- **Feature**: Remove Friend - `DELETE` - `<Sprint3>`
    - Actor
        - (Logged in) User
    - Precondition:
        - The user has to be logged in
        - The user is a "1-chon" with the other person
    - Trigger:
        - The user clicks remove friend button in the 1)friend profile page or in the 2)index page friend popup
    - Scenario:
        - A-1) The user goes into 1-chon friend profile
        - A-2) The user clicks ‘remove friend’ button in the profile page
        
        - B-1) The user is in the visual graph page(index page)
        - B-2) The user clicks the photo of the 1-chon friend
        - B-3) A popup showing what the user can do is shown (’View Profile’, ‘Expand friends’, ‘Remove friend’)
        - B-4) The user clicks ‘remove friend’ button
    - Exception:
        - The other friend has already removed the friend request beforehand
        - Response to exception:
            - The user is notified the friend request does not exist and the get friend list is called
    - Acceptance Test:
        - Given that the user’s 1-chon friend is in a friend relationship
        - When the user clicks remove friend button
        - Then the user is shown a confirm modal whether to really remove the friend
        - When the user confirms the action
        - The friend relationship is removed and the friend list is refreshed
    - Update:
        - (11/11): Pushed back to `<Sprint4>`: all friend request related work to be completed in `<Sprint4>`;
        - (11/26) Completed.

- **Feature**: Search Friend with or without pre-provided Tags- `GET` - `<Sprint4>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - The user has to have at least one "1-chon" connection
    - Trigger:
        - The user clicks on the search button, or clicks on the search button after selecting pre-provided tags
    - Scenario:
        - A-1) The user accesses the search page and clicks on search without any tags
        - A-2) Then the user’s "1-chon" and "2-chon" users are listed up
        - B-1) The user accesses the search page and clicks on search with a specific tag
        - B-2) Then the user’s "1-chon" and "2-chon"  users with the specific tag are listed up
    - Exception:
        - If the user has no "1-chon" connection, display a message "You do not have any connections. Expand your network!" and stay in the search page.
    - Acceptance Test:
        - Given the user has some number of "1-chon" and "2-chon" users
        - When the user enters a tag(can be none) and clicks the search button
        - Users that have the tag are listed up
    - Update:
        - (11/11): Pushed back to `<Sprint4>`: all search & filtering related work to be completed in `<Sprint4>`;
        - (11/26) Completed.

- **Feature**: Designate Quality - `POST` - `<Sprint4>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - The user has at least one "1-chon" connection.
    - Trigger:
        - Either the user has recently established the "1-chon" connection and clicked on the "Evaluate your 1-chon network" button or the user clicked on his "1-chon"’s profile and clicked on "Evaluate your 1-chon network"
    - Scenario:
        - A-1) User has just established a "1-chon" connection with a user
        - A-2) Then a popup shows up: "You have established a connection with {USERNAME}. Evaluate his/her qualities?"
        - A-3) When the user clicks on "Yes" instead of "Later," the user is redirected to the evaluation page
        - B-1) User accesses "1-chon" user’s profile and clicks on "Evaluate Quality" button
        - B-2) The user is redirected to the evaluation page
    - Exception:
        - None. "Evaluate your 1-chon network" is only visible only if the "1-chon" connection is established.
    - Acceptance Test:
        - Given the user has selected at least one of the quality tags
        - When the user selects the "Submit" button
        - The user is alerted "Evaluation Successful" and the database and the evaluated user’s profile are updated.
    - Update:
        - (11/26) Completed.

### Chat
- **Feature**: Start Chat with other Users - `<Sprint5>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - Other users to chat with are either 1-chon or 2-chon of the user
    - Trigger:
        - A) User clicks on the "Start A Chat" button on other user’s profile page
        - B) User clicks on the chat room displayed on "Chats" page
    - Scenario:
        - A-1) User visits other user’s profile page
        - A-2) User clicks on the "Start A Chat" button
        - A-3) User is redirected to "Chat Room" page where the user can chat with other user
        
        - B-1) User moves to "Chats" page which shows the chat rooms in which the user is participated
        - B-2) User clicks on the chat room
        - B-3) User is redirected to "Chat Room" page where the user can chat with other user
    - Exception:
        - The other user is no longer "1-chon" or "2-chon" of the user (due to the change of friend network)
            - Display an error message "You can’t chat with this user. Check your friend network." and redirect to the main page
    - Acceptance Test:
        - Given the user is on other user’s profile page or "Chats" page
        - When the user clicks on the "Start A Chat" button or clicks on the chat room
        - Then the user is redirected to "Chat Room" page where the user can chat with other user
    - Update:
        - (11/11): Pushed back to `<Sprint5>`: all chat related work pushed to `<Sprint5>` due to its low priority;

- **Feature**: Send a message to 1-chon, asking for an introduction to his/her 1-chon - `<Sprint4>`
    - Actor:
        - (Logged in) User
    - Precondition:
        - The user has "1-chon" connection, and the user’s "1-chon" has "1-chon" connections ("2-chon" to the user)
    - Trigger:
        - The user clicks on "Ask {"1-chon"} about {"2-chon"}" button from the "1-chon"’s profile page
    - Scenario:
        - User visits "1-chon"’s profile page
        - User finds a "2-chon" user that the user wants to reach out
        - The user clicks on "Ask {"1-chon"} about {"2-chon"}" button and a preconfigured message is sent to the "1-chon" user
    - Exception:
    - Acceptance Test:
        - Given a user has a "1-chon" connection with a user who has at least one "1-chon" connection
        - When the user clicks on the "Ask {"1-chon"} about {"2-chon"}" button
        - Then the preconfigured message to the "1-chon" is sent.
    - Update:
        - (11/11): Pushed back to `<Sprint5>`: all chat related work pushed to `<Sprint5>` due to its low priority;

### Friend Network Graph
- **Feature**: View Friend Network Graph- `GET` - `<Sprint2,3>`
    - Actor:
        - (Registered & Logged in) User
    - Precondition:
        - User has at least one friend
    - Trigger:
        - User goes to the main page
    - Scenario:
        - User goes to the main page
        - Friend network graph of the user is displayed
        - User can view up to N (user may configure) number of "1-chon"s and up to specific number (depends on N) of "2-chon"s
    - Exception:
        - User has no friend
    - Acceptance Test:
        - Given the user has at least one friend
        - When the user goes to the main page
        - Then the friend network graph is displayed and the user can view specific number of his/her "1-chon"s and "2-chons"
    - Update:
        - (11/11): Completed.


- **Feature**: Expand Friend Network - `<Sprint3>`
    - Actor: (Registered & Logged in) User
    - Precondition:
        - User is in the main page
        - User has at least one 1-chon who has 2-chons
        - User clicks the node of 1-chon
    - Trigger:
        - The user clicks "Expand Network" button in the popup.
    - Scenario:
        - User clicks the node of 1-chon
        - A popup showing what the user can do regarding with the 1-chon appears (ex. "Expand Network", "See Profile", "Remove Friend"
        - User clicks the "Expand Network" button
        - User is shown an 1-chon centered friend network graph
    - Exception:
        - 1-chon does not have any 2-chon
        - Response to Exception) In the popup the "Expand Network" is not shown in the first place
        - User does not have any 1-chon
    - Acceptance Test:
        - Given the user clicks the node of 1-chon on the friend network graph
        - When the user clicks "Expand Network" button in the popup
        - Then the user is shown an "1-chon" centered friend network graph
    - Update:
        - (11/11): Pushed back to `<Sprint4>`
        - (11/26) Completed.


- **Feature**: Update New Connection and Show on Graph - `<Sprint3>`
    - Actor:
        - (Registered & Logged in) User
    - Precondition:
        - User has room for new 1-chon connection
    - Trigger:
        - New 1-chon connection is made
    - Scenario:
        - User has made a new 1-chon connection
        - User goes to the main page
        - New 1-chon connection is visually displayed as a graph and also displayed in the sidebar.
    - Exception: None
    - Acceptance Test:
        - Given user has room for new 1-chon connection.
        - When new 1-chon connection is made.
        - Then the new 1-chon connection is visually updated in main page.
    - Update:
        - (11/11): Pushed back to `<Sprint4>`
        - (11/26) Completed.

## User Interface Requirements
[link](https://www.figma.com/file/KTmJV1srnfWqEFGf9UE6O6/linklink?node-id=0%3A1)
<p align="center">
<img width="641" alt="figma" src="https://user-images.githubusercontent.com/59333353/195509428-4e00e897-f466-4291-a973-2b161290dbaa.png">
<br>
<em>
Fig. 2 - Capture of the Figma page of LinkLink 
</em>
</p>