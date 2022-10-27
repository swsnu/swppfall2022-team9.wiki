## Document Revision History

```
Rev. 1.0 2022-10-23 - initial version
```

## System Architecture
### Model
![image](https://user-images.githubusercontent.com/74580163/198343521-175cb9bc-29e0-4af8-860f-ad051077f8d8.png)

Note that for each class, its unique identifier (primary key) is put in bold, and fields that have foreign key relationships to other classes are put in italics. Also the variable “`n`" denotes the maximum number of one-chon relationships a user can maintain.

### View
![image]()

- Home(`/`)
    - Show user’s friend network visual graph, composed of “all” 1-chons and “some” 2-chons, with the user at the center.
    - A user can pan or zoom the graph using a mouse our touch
    - A user can see a new graph with an 1-chon located at the center and the 2-chons of that 1-chon by clicking “Expand Network” button on a specific 1-chon
    - A user can filter the nodes and be shown a new graph by searching on specific keywords (the 1-chon or 2-chon connections that match the search conditions are highlighted)
    - A user can navigate to user profile by clicking a user in the friend sidebar tab or a user node in the visual graph

- Sign Up(`/signup`)
    - Get `name`, `email`, `nickname`, `password`, `passwordConfirm` as input.
    - When `Sign Up` button is clicked with valid input, go to Home page.

- Forgot Account (`/user/forgot`)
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

- Change Password (`/profile/:userId/change-pw`)
    - Two input forms: `New Password` and `Confirm Password`
    - When `Reset Password` button is clicked with valid input, go to Profile page.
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

- Chat Room (`/chat/:chatLogId`)
    - Show the chat logs of the chat room.
    - When `Send` button is clicked with non-empty message input, send a message.

- Verification (`verification/?token=${token}`)
    - The page that user is shown when user clicks `confirm email` through their personal emails
    - The registration process is completed

### Controller
![image]()

## Design Details
