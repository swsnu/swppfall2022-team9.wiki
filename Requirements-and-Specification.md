## ****Document Revision History****

Rev. 1.0 2022-10-05 - initial version
Rev. 1.1 2022-10-13 - S

## ****Project Abstract****

The process of reaching out and connecting to new connections can be time-consuming and inefficient. For example, for emerging startups of small sizes are especially vulnerable to the risks of recruiting someone that does not fit, or that is underqualified. 

With LinkLink, you can search and reach out to trustworthy and verified personnel - guaranteed by a direct mutual connection. In particular, in LinkLink, we limit the maximum number of connections a user can maintain - hence you are guaranteed to have 

1. A reliable connection
2. A limited number of candidates to review

You can freely explore the connections by browsing through our pleasing UI that visualizes the connections using graph, or by searching the users through tags that describe their professions.

Once you discover a competent candidate, reach out to the user using our built-in messenger system that is lean and convenient. Chat with the user, exchange contacts and talk more about recruitment if you are interested.

To fully utilize LinkLink, make sure to manage your connections well. Invite your trusted colleagues to populate the LinkLink ecosystem! Faithfully describe their qualities and traits by selecting appropriate hashtags LinkLink provides, so others can efficiently find someone they are intereseted in.

## ****Customer****

We target groups of people sharing a common denominator and background and looking for new and reliable connections with other people. 

For the purpose of this project, we focus our development for recruiting, for example for startups, but this app can be utilized for other purposes, such as recruiting club members or study members, coffee-chats, or any interesting side projects. Regardless, our target group must shares a common denominator.

## ****Competitive Landscape****

There are tons of social networking services each finetuned for their own purposes. For example, Facebook targets users who want to keep up with their everyday friends, while LinkedIn specifically targets users who want to engage with their professional networks for career development. In South Korea, there are some social networking services like Naver Band, which facilitates group communication. In particular, Naver Band is useful since its service is connected to users’ Naver accounts, which are connected to many convenient features provided by Naver.

Our product, LinkLink, is different in the sense that we limit the browsing process only to the users that share a mutual connection - that is, one cannot search an arbitrary user. Hence, the connections one user maintains determine the new connections the user will see. Therefore, all users will be motivated to maintain only the most entrusted colleagues. This also leads to another positive side effect - a user is exposed to at most n(n-1) connections, where n is the number of maximum connections a single user can maintain. This functionality separates LinkLink from other social networking services, and will serve as a compact source for reliable networking.
<p align="center">
<img width="641" alt="competitor analysis" src="https://user-images.githubusercontent.com/59333353/195507341-9b183e19-6669-4190-b9d5-6ef250a679a8.png">
<br>
<em>
Fig.1 - Qualitative Analysis of Competing Services
</em>
</p>


## ****User Story****

### Authentication
- **Feature**: Sign up manually - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:


- **Feature**: Sign up with invitation - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Login - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Find Forgotten Email or Password - `GET`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Reset Password - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

### Profile
- **Feature**: Create Profile - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Edit Profile - `PUT`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: View Other User's Profile - `GET`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

### Friend Request
- **Feature**: Accept a friend invitation (In-app only) - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Check Friend Requests - `GET`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Send Friend Request in App - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Copy Friend Request Link - `GET`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Decline Friend Request - `PUT`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Add Friend through Friend Invite - `PUT`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

### Manage Friends
- **Feature**: View my Friends(1-chon, 2-chon) List Sidebar- `GET`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Remove Friend - `DELETE`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Search Friend with or without pre-provided Tags- `GET`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Designate Quality - `POST`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

### Chat
- **Feature**: Start Chat with other Users
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Send a message to 1-chon, asking for an introduction to his/her 1-chon
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

### Friend Network Graph
- **Feature**: View Friend Network Graph- `GET`
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Expand Friend Network
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

- **Feature**: Update New Connection and Show on Graph
  - Actor:
  - Precondition:
  - Trigger:
  - Scenario:
  - Exception:

## User Interface Requirements
[link](https://www.figma.com/file/KTmJV1srnfWqEFGf9UE6O6/linklink?node-id=0%3A1)
<p align="center">
<img width="641" alt="figma" src="https://user-images.githubusercontent.com/59333353/195509428-4e00e897-f466-4291-a973-2b161290dbaa.png">
<br>
<em>
Fig. 2 - Capture of the Figma page of LinkLink 
</em>
</p>