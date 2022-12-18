## Document Revision History

```
Rev. 1.0 2022-10-23 - initial version
Rev. 1.1 2022-10-28 - Final Version
Rev. 1.2 2022-11-04 - Modification in diagram and friend request api
Rev. 1.3 2022-11-05 - Addition of /account page
Rev. 2.0 2022-11-11 - Sprint 3 update
Rev. 3.0 2022-11-26 - Sprint 4 update
```

## System Architecture
### Model
![linklink-class diagram drawio](https://user-images.githubusercontent.com/57612141/199860751-fff519e7-a267-472f-b6b2-224a3adbaff0.png)

Note that for each class, its unique identifier (primary key) is put in bold, and fields that have foreign key relationships to other classes are put in italics. Also the variable “`n`" denotes the maximum number of one-chon relationships a user can maintain.

### View
[views_final.pdf](https://github.com/swsnu/swppfall2022-team9/files/9889432/views_final.pdf)

![views](https://user-images.githubusercontent.com/59333353/198662080-133aa138-2cf4-4f8a-8536-0de93565dda3.png)

- Home(`/`)
    - Show user’s friend network visual graph, composed of “all” 1-chons and “some” 2-chons, with the user at the center.
    - A user can pan or zoom the graph using a mouse our touch
    - A user can see a new graph with an 1-chon located at the center and the 2-chons of that 1-chon by clicking “Expand Network” button on a specific 1-chon
    - A user can filter the nodes and be shown a new graph by searching on specific keywords (the 1-chon or 2-chon connections that match the search conditions are highlighted)
    - A user can navigate to user profile by clicking a user in the friend sidebar tab or a user node in the visual graph

- Sign Up(`/signup`)
    - Get `name`, `email`, `nickname`, `password`, `passwordConfirm` as input.
    - When `Sign Up` button is clicked with valid input, go to Home page.

- Account(`/account`)
    - Get basic user info from server
    - Show user name, user email and change password button

- Change Password (`/account/password`) - for logged in users
    - Two input forms: `New Password` and `Confirm Password`
    - When `Reset Password` button is clicked with valid input, go to Account page(/account).

- Forgot Account (`/account/forgot`)
    - Renders two buttons `Find Email` or `Find Password`
    - When `Find Email` button is clicked, an input form for username shows up along with `Find ID`button.
    - When `Find Password` button is clicked, an input form for email shows up along with `Send Reset Mail` button.
    - When `Find ID` button is clicked, an alert is sent with the user’s username. When `Send Reset Mail` button is clicked, an alert saying “Password reset email has been sent” shows up.
    - Both alerts have a `Confirm` button which, when clicked, redirects the user to login page.

- Profile (`/profile/:userId`)
    - User’s profile picture, name, major, tags, website, introduction, and Friend’s Skills chart are shown.
    - If the user visits his/her own profile page, `Edit Profile` button is rendered, which when clicked, redirects the user to `Edit Profile` page.
    - If the user visits other user’s profile page, list the quality tags that the user’s connected users(friends) have listed.
    - Also render a tab saying `Ask {USER} to introduce me to...` which lists the user’s one-chon users, which displays the user’s profile picture, name, major, and tags.
    - The user’s one-chon list can be scrolled down.
    - For each list item, a button `Ask {USER} about {ONE_CHON_USER}` is shown. When this button is clicked, an automated message is sent to the user (of the current profile page), and the user is redirected to a chat page with the user of the current profile page.

- Create Profile (`/profile/:userId/create`)
    - Get `skillTag`, `education`, `imageUrl`, `introduction`, `website`, `gender`, `birthDate` as input.
    - When `Create` button is clicked with valid input, go to Profile page.

- Change Profile (`/profile/:userId/change`)
    - Show user’s profile image along with a `Change Image` button, which when clicked, prompts the user to upload a photo
    - Lists the user’s major, quality tags, and websites which can be modified with appropriate input forms.
    - An input form which accepts paragraphs, entitled `Introduction`
    - `Change Profile` button which when clicked, updates the user’s profile given that all requested updates are valid


- Evaluate Quality (`/profile/:userId/eval`)
    - An input form that searches through the pre-registered tags are shown to the user.
    - With an empty input, some recommended tags are shown.
    - With an input, tags that contain the input string are shown.
    - The tags are buttons which can be clicked. When clicked, the color of the button changes, meaning that the tags have been selected.
    - When `Submit` button is clicked, the selected tags are updated to the user.
    - When no tags are selected and `Submit` button is clicked, an alert saying “You have not selected any tags” shows up.

- Search
    - An input form that searches through the one-chon and two-chon users are shown to the user.
    - A user can search directly by user’s name, or by quality tags.
    - Upon clicking the `Search` button, one-chon and two-chon users that have matching names or tags are listed.
    - For each element in the result list, user’s profile picture, major, tags, and the connection status are shown.
    - If the user is not connected to the queried user, an `Add to Network` button is shown, which when clicked, alerts the user “Friend Request Sent” with `Confirm` button.
    - When `Confirm` button is clicked, the user stays in the page, and the connection status of the user is updated appropriately.

- Chat Room List (`/chat`)
    - Show chat rooms in which I participate.
    - When click a chat room, go to corresponding Chat Room page.

- Chat Room (`/chat/:chatRoomName`)
    - Show the chat logs of the chat room.
    - When `Send` button is clicked with non-empty message input, send a message.

- Verification (`verification/?token=${token}`)
    - The page that user is shown when user clicks `confirm email` through their personal emails
    - The registration process is completed

### Controller
![linklink controller diagram drawio](https://user-images.githubusercontent.com/37995888/198358123-a474e54a-e27f-4a24-acd1-07fc47071784.png)
---

## Design Details
### Frontend Design
#### Components

- Home (`/?invitation=${friendRequestToken}`)
    - `setFriendRequestToken()` : sets a friend request token when user has entered linklink with a invite url
    - `onClickUserNode()` : shown a popup showing what the user can do with the user(1-chon: ‘Expand Network’, ‘See Profile’, ‘Remove Friend’ / 2-chon: ‘See Profile’, ‘Add Friend’)
        - `onClickExpandNetwork()` : sets the selected 1 chon at the center of the graph with the 2 chons of that 1 chon sprouted out
        - `onClickSeeProfile()` : navigates to the selected user’s profile
        - `onRemoveFriend()` : removes the friend relationship with the 1 chon user
        - `onAddFriend()` : sends a friend request to the 2 chon user
    - `getPointFromTouchyEvent()` : return offsetX and offsetY of mouse event or touch event
    - `onMouseDown()` : specifies what should happen when mouse is down on canvas - add event listener for mouse move handle panning or zoom
    - `onMouseUp()` : removes event listener for handling panning or zoom
    - `onMouseOut()` : removes event listener for handling panning or zoom
    - `setPanZoom()` : sets pan zoom value
        - `handlePanning()` : used for panning the graph
        - `handleWheel()` : used for handling zooming with mouse wheel
        - `handlePinchZoom()` : used for handling zooming with touch
    - `initialize()` : initializes the visual graph canvas (sets the event listeners for mouse down, mouse up and mouse out)
    - `render()` : renders the visual graph canvas nodes and lines
    - `getOneAndTwoChonCoordinates()` : calculates the position for 1 chon and 2 chone nodes
    - `getScreenPoint()` : returns the corrected offset x and offset y based on current pan zoom values
    - `convertCartesianToScreen()` : changes cartesian coordinates to screen coordinates
    - `drawNodes()` : draws all the nodes of the user
        - `setChonNodes()` : sets the nodes of chon
        - `setCurrentUserNode()` : sets the node of the current user (located on the center)
        - `drawUserNode()` : draw the users node as an arc
    - `drawLine()` : draw line connecting 1 chon and 2 chon or 1 chon and current user
    - `setSize()` : sets the current size of the canvas. used when window is resized
        - `setWidth()` : sets the width of the canvas
        - `setHeight()` : sets the height of the canvas
    - `clear()` : clears the canvas elements such as nodes or lines
    - `destroy()` : removes all event listeners

- Sign Up (`/signup`)
    - `validateForm()`
        
        ```tsx
        value = {
        	name: string,
        	email: string,
        	nickname: string,
        	password: string,
        	passwordConfirm: string,
        }
        ```
        
        - check validity of the inputs using RegExp.
        - returns `true` if all of the input are valid, else `false`.
    - `handleInputXXXChange()`
        - XXX corresponds to each input.
        - using `useState()`, updates states of input when called.
    - `onClickSignUpButton()`
        - if form is valid, send `POST` request to `/api/user` API and redirect to Home page(`/`).
        - else, show alert message specifying invalid input.

- Forgot Account (`/user/forgot`)
    - `handleInputXXXChange()`
        - XXX corresponds to each input. (email and password)
        - using `useState()`, updates states of input when called.
    - `onClickFindPasswordButton()`
        - render an input form handling email inputs
        - disable `Send Reset Email` button if the input is empty or is in invalid format
    - `onClickFindIDButton()`
        - render an input form handling ID inputs
        - disable `Find ID` button if the input is empty
    - `onClickSubmitFindIDButton()`
        - check the database of users with the given username
        - returns `true` if the given username exists and show an alert prompt
        - returns `false` if the given username does not exist in DB and show an alert prompt with an error message
    - `onClickSubmitResetEmailButton()`
        - check the validity of the input email using RegExp
        - returns `false` if the input email is invalid or if the request to send the email failed
        - returns `true` if the email is sent

- Profile (`/profile/:userId`)
    - `onClickStartChatButton()`
        - redirect the user to a chatting page with the current user
    - `onClickEvaluateQualityButton()`
        - redirect the user to evaluate quality page of the current user
    - `onClickAsk1ChonAbout2ChonButton()`
        - send a pre-generated message to the current user and redirect the user to the chat page with the current user

- Create Profile (`/profile/:userId/create`)
    - `validateForm()`
        
        ```tsx
        value = {
        	skillTag: {name: string},
        	education: {
        		school: string,
        		major: string,
        		dateStart: datetime,
        		dateEnd: datetime,
        	}
        	imageUrl: string,
        	introduction: string,
        	website: string,
        	gender: Enum[Male, Female, None],
        	birthDate: datetime,
        }
        ```
        
        - check validity of the inputs using RegExp.
        - returns `true` if all of the input are valid, else `false`.
    - `handleInputXXXChange()`
        - XXX corresponds to each `string` type input.
        - using `useState()`, updates states of input when called.
    - `onClickCreateButton()`
        - if form is valid, send `POST` request to `/api/profile` API and redirect to Profile page(`/profile/:userId`).
        - else, show alert message specifying invalid input.

- Change Profile (`/profile/:userId/change`)
    - `onClickChangeImageButton()`
        - render a form where the user can upload a photo
        - if the user has not uploaded any image, disable `Upload Image` button
        - returns `true` if the upload process was successful; return `false` on error
    - `handleInputXXXChange()`
        - XXX corresponds to each `string` type input.
        - using `useState()`, updates states of input when called.
    - `handleAddTagsInput()`
        - input form which can be used to filter through the existing tags
        - returns `true` if the input matches one of the provided tags, and enables `AddTagsButton`
        - returns `false` otherwise. Disable `AddTagsButton`
    - `onClickAddTagsButton()`
        - update the tags and display on the Tags List
        - create a new input form on the right
    - `onClickChangeProfileButton()`
        - Validate the input: tags and website by using filters and RegExp
        - returns `true` if all inputs are valid; update the user’s profile in DB
        - returns `false` if any of the input is invalid; alert the user with an error message.

- Change Password (`/profile/:userId/change-pw`)
    - `handleInputXXXChange()`
        - XXX corresponds to each `string` type input.
        - using `useState()`, updates states of input when called.
    - `onClickChangePasswordButton()`
        - check if the new password and confirm passwords are equal
        - returns `false` with an error message prompt if the two are not equal
        - returns `true` otherwise, render a prompt with a message “Password was changed successfully” and update the database

- Evaluate Quality Page (`/profile/:userId/eval`)
    - `handleInputXXXChange()`
        - XXX corresponds to each `string` type input.
        - using `useState()`, updates states of input when called.
    - `onClickSubmitButton()`
        - alert the user that quality evaluation was successful
        - reflect the changes to the profile analysis of the user that has been updated
        - navigate the user back to the profile page of the user that has been evaluated

- Chat Room List (`/chat`)
    - `onClickChatRoom()`
        - Redirect to selected Chat Room page(`/chat/:chatRoomId`)

- Chat Room (`/chat/:chatRoomId`)
    - `chatInput(content: string)`
        - takes chat message input as string
    - `onClickSendButton()`
        - if the `content` of `chatInput` is not empty, send `POST` request to `/api/chat/:chatRoomId` API.
        - else, the button is disabled.
    - `onClickUser()`
        - redirect to selected user’s Profile page(`/profile/:userId`).

- Verification (`/verification/?token=${token}`)
    - `checkVerificationToken()` :
        - `POST` request to the server with the query param sent as a body

#### Subcomponents

- NavBar
    - `onClickLogo()` : navigate to homeapge
    - `onClickNotifications()` : opens a popup of notifications (friend requests)
        - `onAcceptFriendRequest()` : accept a friend request shown in the notification popup
        - `onDeclineFrinedRequest()` : decline a friend request shown in the notification popup
    - `onClickChats()` : navigates to chat room page
    - `onClickSearch()` : navigates to search page
- FriendListSideBar
    - `onToggleExpandOneChon()` : shows/hides the 2 chon of the clicked 1 chon user
    - `onClickUser()` : navigates to user profile page


### Backend Design
#### REST API

| Model | API | GET | POST | DELETE | PUT |
| --- | --- | --- | --- | --- | --- |
| Auth | /api/auth/signup/ | X | Create new user | X | X |
|  | /api/auth/signin/ | X | Log in | X | X |
|  | /api/auth/signout/ | Log out | X | X | X |
|  | /api/auth/verify/:token/ | X | Verify registeration token/password reset token | X | X |
|  | /api/csrf_token/ | Get csrf token | X | X | X |
| LinkLinkUser | /api/user/ | Get my user info | Create new user | Delete user | Edit my user info |
|  | /api/user/friendRequestToken/ | Get my friendRequestToken | X | X | X |
|  | /api/user/friend/ | Get my friends(both 1-chons and 2-chons)| X | X | X |
|  | /api/user/:userId/ | Get specific user info | X | Delete specific user | Edit specific user info |
| Profile | /api/profile/ | X | X | X | Edit my profile |
|  | /api/profile/:userId/ | Get selected profile| X | X | X |
| SkillTag | /api/skills/ | Get all SkillTags | X | X | X |
|  | /api/skills/:userId/ | Get skill tags of specific user | X | X | Edit skill tags of specific user |
| QualityTag | /api/qualities | Get all QualityTags | X | X | X |
|  | /api/qualities/:userId | Get quality tags of specified user | Create/Edit quality tags of specific user | X | X |
| FriendRequest | /api/friendRequest/ | Get all my pending FriendRequests | Send FriendRequest | X | X |
|  | /api/friendRequest/?friendId1=:userId1&friendId2=:userId2/ | Get FriendRequest with friendId1=userId1 and friendId2=userId2 | X | X | X |
|  | /api/friendRequest/:friendRequestId/ | X | X | X | Edit specific FriendRequest(Accept or Reject) |
| Chat | /api/chat/ | Get my chat rooms | Create new chatroom | X | X |
|  | /api/chat/:chatRoomId/ | Get specific chat room | X | Delete specific chat room | Edit specific chat room |
| Find/Reset Account | /api/account/email/ | X | Return email of the post body nickname | X | X |
|  | /api/account/password/ | X | Verify token for resetting email is created. Send password reset email to the post body email | Authenticated user changes password(new password is sent as body) | X |
|  | /api/account/password/token | X | X | Unauthenticated user changes password(token and new password is sent as body) | X |

+ Update: (Sprint3, 11/12): Update REST API table to sprint 3 updated version.
+ Update: (Sprint4, 11/26): Update REST API table to sprint 4 updated version.

### Implemented REST API Specification

- GET `/api/csrf_token/`
    
    Scenario: Get CSRF Token
    
    Status Code Table:
    
    | Success | 204 |
    | --- | --- |
    | Fail |  |
    | Exceptions | 405 |
    
    Request Body Format: `{}`
    
    Successful Response (`status=204`): `{}`
    + Update: (Sprint3, 11/12): Update REST API to sprint 3 updated version.
    
- POST `/api/auth/signup/`
    
    Scenario:
    
    When user enters (username, password, email, firstname, lastname) and requests signup,
    
    1. Create django User object
    2. Create LinkLinkUser object with emailValidated=False
    3. Create Verification object
    4. Send register email to linklinkuser.email_unique
    
    Status Code Table:
    
    | Success | 201 |
    | --- | --- |
    | Fail |  |
    | Exceptions | 405, 400 |
    
    Request Body Format:
    
    ```json
    {
        "username": "username",
        "password": "password",
        "email": "email",
        "firstname": "firstname",
        "lastname": "lastname"
    }
    ```
    
    Successful Response (`status=201`) : `{}`
    + Update: (Sprint3, 11/12): Update REST API to sprint 3 updated version.
    
- POST `/api/auth/signin/`
    
    Scenario:
    
    When user enters (username, password),
        1. Validate whether username + password exists
        2-1. If emailValidated, login & return currentUser body
        2-2. Else, find register verification token and resend register email
    
    Status Code Table:
    
    | Success | 200 |
    | --- | --- |
    | Fail | 401, 401 |
    | Exceptions | 405, 400 |
    
    Request Body Format:
    
    ```json
    {
        "username": "username",
        "password": "password"
    }
    ```
    
    Successful Response(`status=200`) : 
    
    ```json
    {
        "id": 1,
        "email": "email",
        "username": "username",
        "firstname": "firstname",
        "lastname": "lastname"
    }
    ```
    
    Fail (`status=401`): Incorrect username or password.
    
    Fail Response:
    
    ```json
    {"message": "incorrect username or password."}
    ```
    
    Fail (`status=401`): not emailValidated. 
    
    Fail Response:
    
    ```json
    {"message": "Account {username} exists, but is not validated. A validation email has been resent to {email}."}
    ```
    + Update: (Sprint3, 11/12): Update REST API to sprint 3 updated version.

- GET `/api/auth/signout/`
    
    Scenario:
    
    For a logged in user, sign out the user
    
    Status Code Table:
    
    | success | 204 |
    | --- | --- |
    | fail |  |
    | exceptions | 405, 401 |
    
    Request Body Format: `{}`
    
    Successful Response (`status=204`): `{}`
    + Update: (Sprint3, 11/12): Update REST API to sprint 3 updated version.
    
- GET `/api/auth/verify/:token`
    
    Scenario:
    
    When user clicks link from email,
        1. Find Verification object with token=token
        2-1. If Register: check token expire, set user's emailValidated as True
        2-2. Elif Password: `TODO`
    
    Status Code Table:
    
    | success | 200 |
    | --- | --- |
    | fail | 401 |
    | exceptions | 405 |
    
    Request Body Format: `{}`
    
    Successful Response (`status=200`): `{"message":"Successfully verified."}`
    
    Fail (`status=401`): token has expired.
    
    Fail Response: `{"message":"Token Expired"}`
    + Update: (Sprint3, 11/12): Update REST API to sprint 3 updated version.
    
- GET `/api/user/friend/`
    
    Scenario:
    
    A dict containing user’s onechon+twochon is returned.
    
    Status Code Table:
    
    | success | 200 |
    | --- | --- |
    | fail |  |
    | exceptions | 405, 401 |
    
    Request Body Format: `{}`
    
    Successful Response (`status=200`): a dict containing user’s onechon+twochon.
    
    Successful Response Example:

    <img src="https://user-images.githubusercontent.com/37995888/201458853-92430a49-bc32-4693-89b5-f419c18d0d1d.png" width="600">
    
    + Update: (Sprint3, 11/12): Update REST API to sprint 3 updated version.
    
- POST `/api/profile/`
    
    Scenario:
    
    When user enters the required information and POST profile,
    
    Profile is created
    
    Status Code Table:
    
    | Success | 201 |
    | --- | --- |
    | Fail |  |
    | Exceptions | 405, 401 |
    
    Request Body Format:
    
    ```json
    {
        "introduction": "long_str",
        "skillTags": [
    	    {"name": "str"}, {"name": "str"}, ...
    	],
        "educations": [
    	    {
    		"school": "str",
    		"major": "str",
    		"dateStart": "20xx-xx-xx",
    		"dateEnd": "20xx-xx-xx"
    	    },...
    	],
        "jobExperiences": [
    	    {
    		"company": "str",
    		"position": "str",
    		"dateStart": "20xx-xx-xx",
    		"dateEnd": "20xx-xx-xx"
    	    },...
    	],
        "website": "webUrl",
    	"imgUrl": "imgUrl"
    }
    ```
    
    Request Body Format Example:
    
    ```json
    {
        "introduction": "안녕하세요 박재승입니다.",
        "skillTags": [
            {"name": "Frontend"},
            {"name": "Backend"}
        ],
        "educations": [
            {
                "school": "서울대학교",
                "major": "자유전공학부",
                "dateStart": "2017-03-01",
                "dateEnd": "2023-02-28"
            }
    	],
        "jobExperiences": [
            {
                "company": "랩",
                "position": "Intern",
                "dateStart": "2019-06-01",
                "dateEnd": "2020-06-01"
            }
        ],
        "website": "jaeseung@pr.com",
        "imgUrl": "jaeseungimage.com"
    }
    ```
    
    Successful Response (`status=201`) : `{}`
    + Update: (Sprint3, 11/12): Update REST API to sprint 3 updated version.

- PUT `/api/profile/`
    
    Scenario: When user enters profile info and puts,
    1. Find Profile object, if it exists
    2. Construct new profile object and save
    
    Status Code Table:
    
    | Success | 200 |
    | --- | --- |
    | Fail | 404 |
    | Exceptions | 405 401 |
    
    Request Body Format:
    
    ```json
    {
        "introduction": "안녕하세요 박재승입니다.",
        "skillTags": [
            {"name": "Frontend"},
            {"name": "Backend"}
        ],
        "educations": [
            {
                "school": "서울대학교",
                "major": "자유전공학부",
                "dateStart": "2017-03-01",
                "dateEnd": "2023-02-28"
            }
    	],
        "jobExperiences": [
            {
                "company": "교수님 랩",
                "position": "Intern",
                "dateStart": "2019-06-01",
                "dateEnd": "2020-06-01"
            }
        ],
        "website": "jaeseung@pr.com",
        "imgUrl": "jaeseungimage.com"
    }
    ```
    
    Fail(`status=404`): SkillTag Not Found.
    
    Fail Response:
    
    ```json
    {"message": "SkillTag {skill_tag} not found."}
    ```
    
    Successful Response Body Example(`status=200`):
    
    ```json
    {
        "introduction": "안녕하세요 박재승입니다.",
        "skillTags": [
            {"name": "Frontend"},
            {"name": "Backend"}
        ],
        "educations": [
            {
                "school": "서울대학교",
                "major": "자유전공학부",
                "dateStart": "2017-03-01",
                "dateEnd": "2023-02-28"
            }
    	],
        "jobExperiences": [
            {
                "company": "교수님 랩",
                "position": "Intern",
                "dateStart": "2019-06-01",
                "dateEnd": "2020-06-01"
            }
        ],
        "website": "jaeseung@pr.com",
        "imgUrl": "jaeseungimage.com"
    }
    ```
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.
    
- GET `/api/profile/:userId/`
    
    Scenario: User requests profile of userId
    
    Status Code Table:
    
    | Success | 200 |
    | --- | --- |
    | Fail | 404, 403 |
    | Exceptions | 405, 401 |
    
    Request Body Format: `{}`
    
    Fail(`status=404`): userId User does not exist.
    
    Fail Response:
    
    ```json
    {"message": "userId={userId} not found."}
    ```
    
    Fail(`status=403`): User does not have read permission.
    
    Fail Response:
    
    ```json
    {"message": "No read permission for userId={userId}."}
    ```
    
    Response Body Format:
    
    ```json
    {
        "introduction": "안녕하세요 박재승입니다.",
        "skillTags": [
            {"name": "Frontend"},
            {"name": "Backend"}
        ],
    		"qualityTags": [
    				{"name": "Loyal"},
    				{"name": "Sincere"}
    		],
        "educations": [
            {
                "school": "서울대학교",
                "major": "자유전공학부",
                "dateStart": "2017-03-01",
                "dateEnd": "2023-02-28"
            }
    	],
        "jobExperiences": [
            {
                "company": "교수님 랩",
                "position": "Intern",
                "dateStart": "2019-06-01",
                "dateEnd": "2020-06-01"
            }
        ],
        "website": "jaeseung@pr.com",
        "imgUrl": "jaeseungimage.com"
    }
    ```
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.
    
- GET `/api/friendRequest/`
    
    Scenario: Get all my pending FriendRequests
    
    Status Code Table:
    
    | Success | 200 |
    | --- | --- |
    | Fail |  |
    | Exceptions | 405 401 |
    
    Request Body Format: `{}`
    
    Response Body Format:
    
    Note that this is for User=1, and **FriendRequests that** **have User=1 as the both sender AND getter** are returned.
    
    ```json
    {
        "friendRequests": [
    	    {
    		"id": 1,
    		"senderId": 1,
    		"getterId": 2,
    		"status": "Pending",
    		"senderImgUrl": "https://jaeseung_image.jpg",
    		"senderName": "박재승"
    	    },
    	    {
    		"id": 5,
    		"senderId": 3,
    		"getterId": 1,
    		"status": "Pending",
    		"senderImgUrl": "https://shinhye_image.jpg",
    		"senderName": "박신혜"
    	    }
    	]
    }
    ```
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.
    
- GET `/api/friendRequest?user1Id=${user1Id}&user2Id=${user2Id}/`
    
    Scenario: If read permission, Get FriendRequest such that `user1Id=${user1Id}&user2Id=${user2Id}`.
    
    Status Code Table:
    
    | Success | 200 |
    | --- | --- |
    | Fail | 403 404 |
    | Exceptions | 405 401 |
    
    Request Body Format: `{}`
    
    Fail(`status=403`): The friendRequest requested does not include current user in both user1 and user2.
    
    Fail Response:
    
    ```json
    {"message": "No read permission for FriendRequest user1Id={user1Id}, user2Id={user2Id}."}
    ```
    
    Fail(`status=404`): Requested FriendRequest does not exist.
    
    Fail Response:
    
    ```json
    {"message": "FriendRequest user1Id={user1Id}, user2Id={user2Id} not found."}
    ```
    
    Successful Response Body Format:
    
    ```json
    {
    	"id": 1,
    	"senderId": 1,
    	"getterId": 2,
    	"status": "Pending",
    	"senderImgUrl": "https://jaeseung_image.jpg",
    	"senderName": "박재승"
    }
    ```
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.
    
- POST `/api/friendRequest/`
    
    Scenario: If there is no FriendRequest, Create FriendRequest to getterId
    
    Status Code Table:
    
    | Success | 201 |
    | --- | --- |
    | Fail | 403 403 |
    | Exceptions | 405 401 400 |
    
    Request Body Format:
    
    ```json
    {
        "getterId": 2
    }
    ```
    
    Fail(`status=403`): A FriendRequest(regardless of state) already exist between senderId ↔ getterId
    
    Fail Response:
    
    ```json
    {"message": "FriendRequest already exists between user1Id={user1Id}, user2Id={user2Id}."}
    ```
    
    Fail(`status=403`): Two users are no longer within twochon relationship.
    
    Fail Response:
    
    ```json
    {"message": "Two users are not within twochon."}
    ```
    
    Successful Response Body Format: `{}`
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.
    
- PUT `/api/friendRequest/:friendRequestId/`
    
    Scenario:
    
    1. Get FriendRequest=friendRequestId
    2. Check write permission of current user
    3. Change status of FriendRequest
    
    Status Code Table
    
    | Success | 200 |
    | --- | --- |
    | Fail | 404 403 403 403 |
    | Exceptions | 405 401 400 |
    
    Request Body Format:
    
    ```json
    {"status": "Accepted"}
    ```
    
    Fail(`status=404`): FriendRequest=friendRequestId not found.
    
    Fail Response:
    
    ```json
    {"message": "FriendRequest id={friendRequestId} not found."}
    ```
    
    Status Transition Table
    
    | Before \ After | Accepted | Pending | Rejected |
    | --- | --- | --- | --- |
    | Accepted | No change | Not allowed | Both |
    | Pending | Getter | No change | Getter |
    | Rejected | Not allowed | Both* | No change |
    
    No change: No state change, do nothing
    
    Illegal: State Change not allowed
    
    Getter: Only Getter has write permission
    
    Both: Both Sender and Getter have write permission
    
    Both*: Both Sender and Getter have write permission, with some additional conditions
    
    - New request should reset sender and getter accordingly
    - New request can be made only if the two LinkLinkUsers are within twochon relationship
    
    Fail(`status=403`): Current user does not have the correct write permission or the state transition is not allowed.
    
    Fail Response:
    
    ```json
    {"message": "Current user has no write permission for FriendRequest id={friendRequestId}. State Transition: {prev_state}->{new_state}."}
    ```
    
    Fail(`status=403`): State transition is not allowed.
    
    Fail Response:
    
    ```json
    {"message": "State Transition: {prev_state}->{new_state} not allowed."}
    ```
    
    Fail(`status=403`): Two users are no longer within twochon relationship.
    
    Fail Response:
    
    ```json
    {"message": "Two users are not within twochon."}
    ```
    
    Successful Response Body Format:
    
    ```json
    {
    	"id": 1,
    	"senderId": 1,
    	"getterId": 2,
    	"status": "Accepted"
    }
    ```
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.
    
- GET `/api/user/friendRequestToken/`
    
    Scenario: Get my FriendRequestToken
    
    Status Code Table:
    
    | Success | 200 |
    | --- | --- |
    | Fail |  |
    | Exceptions | 405 401 |
    
    Request Body Format: `{}`
    
    Response Body Format:
    
    ```json
    {
    	"friendRequestToken": "a8098c1a-f86e-11da-bd1a-00112444be1e"
    }
    ```
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.
    
- POST `/api/profile/uploadImage/`
    
    Scenario: Upload input image to cloudinary and return corresponding cloudinary Url
    
    Status Code Table:
    
    | Success | 200 |
    | --- | --- |
    | Fail |  |
    | Exceptions | 405 401 400 |
    
    Request Body Example:
    
    Form data with “profileImage” as key, image file as value.
    <img src="https://user-images.githubusercontent.com/37995888/204019596-43630985-7ab3-4b78-aa37-50cbf4ccc8bb.png" width="600">
   
    Response Body Example:
    
    ```json
    {"imgUrl": "https://res.cloudinary.com/duyixodey/image/upload/v16326/uwdgew.jpg"}
    ```
    + Update: (Sprint4, 11/26): Update REST API to sprint 4 updated version.


#### Auth

Like any other social networking service, LinkLink supports basic Auth(authentication & authorization) functionalities. Most general functionalities such as login, logout, register(signup) are implemented with Django’s auth app, so their design detail can be omitted. Instead, here are some Auth features of LinkLink that are custom implemented.

- Register with one-chon given friendRequestToken
    - In the registration page, a user can choose to fill in an optional `friendRequestToken` value to the registration form. This token would have been given to this user outside of the app by his/her friend. In this case, after successful account creation, a friend request is sent automatically to the user who issued the friendRequestToken. If he/she accepts the request AND both users have no overflow (see “Friend Request Managment” section for further detail), a mutual one-chon connection is made, and the friend network graph is shown on the homepage of the new user.
- Email authentication to finish account registering
    - After filling in the registration form, the user is mandated to validate the account creation with the email he/she has given. Only after this email validation the account is successfully verified to use our service. This feature is implemented with the `emailValidated` field of the user model. Otherwise, the user is redirected to validation page of the given email when attempting to login.
- Fill in required fields of user profile information
    - After successful account creation and login, the user is directed to his/her profile information fill-in page. The user must fill in all the required fields before using other features of LinkLink. Otherwise, the user is redirected to this profile information fill-in page after login.


#### Key Invariant: Maximum number of one-chon per user

The key invariant that has to be held throughout any point in time of the duration of this app is the maximum one-chon. A user cannot maintain more than the pre-defined maximum number of one-chon connections at any point in time.

This invariant will be continuously tested througout the app, especially during friend request management. A python function named `max_one_chon_invariant` will be imported in every Django module to test this invariant.


#### Friend Request Management

Sending and receiving friend request (one-chon request) is one of the core features of LinkLink. To implement this feature, we use a FriendRequest model. Interestingly, we also use this 

![image](https://user-images.githubusercontent.com/74580163/198346399-d59a762d-23e8-4993-bd7f-6acf3c17efd9.png)

In any case, a “sending” one-chon request (regardless of whether the receiver has maximum number of one-chon connections) action creates a new instance of FriendRequest. The `senderId` and `getterId` is automatically filled in accordingly, and the `status` is initialized to `Pending`.

Here is the friend request management logic of LinkLink, covering all possible cases.

Note that for any given circumstances, the key invariant must hold.

(1) Send New Friend Request

  - **Receiver: two-chon user**

    - if the sender is not overflown:

      - FriendRequest instance is instantiated and sent, with `Pending` status

    - else:

      - Reject this new friend request. (”You already have too many one-chon”)

  - **Receiver: unregistered user**

    - The user should share his/her `friendRequestToken` to the receiver off-app. When the receiver inserts the `friendRequestToken` into his/her app, a new FriendRequest is instantiated with `Pending` status. 

(2) Receive New Friend Request

  - **Sender: two-chon**

    - if receiver rejects:

      - FriendRequest is changed to `Rejected` status. No notification is sent.

    - else if receiver accepts:

      - if both users are not overflown:

        - FriendRequest is changed to `Accepted` status. New one-chon connection is made.

      - else if either of the two is overflown:

        - FriendRequest is changed to `Rejected` status. Both users receive a notification, telling who had an overflow.

  - **Sender: unregistered user**

    - When the receiver inserts the `friendRequestToken` into his/her app

    - if receiver rejects:

      -FriendRequest is changed to `Rejected` status. No notification is sent.

    - else if receiver accepts:

      - if both are not overflown:

        - FriendRequest is changed to `Accepted` status. New one-chon connection is made.

      - else if either one have overflow:

        - FriendRequest is changed to `Rejected` status. Both users receive notification, telling who had an overflow.


#### Permissions

Issuing the correct permission to a given user is another key function of LinkLink. This is a table that specifies the range of permissions given to a single user for each action.

| **Action Type**                                       | **Permission Range**                     |
|-------------------------------------------------------|------------------------------------------|
| Read Profile Permission                               | One-chon \|\| Two-chon                   |
| Write Quality Tag Permission                          | One-chon                                 |
| Send Chat Permission                                  | One-chon \|\| Two-chon                   |
| Search User Permission                                | One-chon \|\| Two-chon                   |
| Send one-chon request                                 | Two-chon                                 |
| Receive friendRequestToken & Make one-chon Connection | Anyone who gave their friendRequestToken |
| Delete one-chon connection                            | One-chon                                 |

Note that in-app searches and accesses are limited to one-chon or two-chon users ONLY, and the only way a user can make entirely new one-chon connection is via a `friendRequestToken`.

---

## Implementation Plan

| Feature | Estimated Time | Sprint | Assignee | Dependency | Risks |
| --- | --- | --- | --- | --- | --- |
| Create Home Page | 3h | 2 | 김동훈 |  |  |
| Sign Up Page | 6h | 2 | 차동주 | Create Home Page |  |
| Graph Panning / Zooming | 40h | 2 | 김동훈 | Graph Visualization |  |
| Model Management(testing server) | 4h | 2 | 이정훈 |  |  |
| Signup & Send Email | 4h | 3 | 이정훈 | | |
| Sign In | 5h | 3 | 이정훈 | Model Management |  |
| Get Friend | 2h | 3 | 이정훈 | Signup & Send Email  |  |
| Database Init | 8h | 3 | 이정훈 | |  |
| Create Profile | 10h | 3 | 이정훈 | Database Init |  |
| Verify Email | 4h | 3 | 이정훈 | Sign up |  |
| Graph Visualization | 48h | 3 | 차동주, 박재승 | Friend Request | Canvas |
| Friend List Sidebar | 5h | 3 | 박재승 | Get Friend |  |
| Create Profile | 10h | 3,4 | 박재승, 김동훈 | Upload Image |  |
| View Profile | 12h | 4 | 박재승, 김동훈| Create Profile |  |
| forgot account(front, back) | 10h | 3 | 김동훈 | Sign up, Sign in |  |
| Sign In (with friendRequestToken) | 6h | 3 | 김동훈 | Sign up |  |
| Navigation Bar | 6h | 3 | 김동훈 |  |  |
| Add Friend | 4h | 4 | 이정훈 | Get Friend |  |
| Friend Request Token (api url) | 8h | 4 | 이정훈 | Model Management | Token Verification |
| Send / Receive Friend Request | 8h | 4 | 이정훈 | Model Management |  |
| Remove Friend | 6h | 4 | 이정훈 | Add Friend | Read Write Permission Management |
| Evaluate Quality Page | 5h | 4 | 박재승 | Create Profile |  |
| Change Profile | 5h | 4 | 박재승, 김동훈 | Create Profile |  |
| Chat (socket) | 12h | 4 | 차동주 | Chat in Django | Chat Backend |
| send email backend(forgot account, sign up) | 8h | 4 | 김동훈 | Sign up, Forgot account |  |
| Chat in Django | 12h | 4 | 차동주 | Friend Request |  |
| Upload image to server (cloudinary) | 10h | 4 | 이정훈 | Create Profile |  |


+ Update: (Sprint3, 11/12): Implementation Plan to sprint 3 updated version.
+ Update: (Sprint4, 11/26): Implementation Plan to sprint 4 updated version.
---

## Testing Plan
### Unit Test
#### Frontend
We will use Jest for frontend unit testing. Our goal is to achieve above 90% statement, branch, and functional code coverage. We will also additionally use jest-canvas-mock to test whether the graph is well drawn on the canvas.

#### Backend
Utilize pytest library to achieve > 90% statement and branch coverage for all backend logic. 

Especially focus on testing the edge cases of the following.

- Friend request overflow edge cases: Test cases where two users have near maximum one-chon capacity and try to establish or delete new relationships.
- Read/write permission checks: Test cases where a user no longer has read or write permissions to a one-chon or two-chon.

### Integration Test
Integration test within and between frontend and backend will focus on testing the following integration cases. These tests will be implemented after each feature is implemented.

- Load the one-chon & two-chon graph visualization every time an one-chon is updated.
- Test backend communication to ensure that malicious race conditions do not occur.
- Test every API call.

### E2E Test

As a potential user, navigate through the app and test out all the user stories from the Requirements&Specifictions documentation. Exploit as many edge cases as possible to ensure the correctness of the application. E2E testing will be mainly conducted in Sprint 5.