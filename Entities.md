### Content
This page describes the following entities defined in the backend:
* [User](#user)
* [Community](#community)
* [Post](#post)
* [Comment](#comment)
* [Rating](#rating)
* [StudyArea](#studyarea)
* [Instructor](#instructor)

![ClassDiagram](https://github.com/The-Agile-Avengers/icu-connect-backend/assets/34037861/4e04bbfc-4358-45d1-bfe5-8a70d20a284c)

### User
The user represents a student and is the object used for authorization and authentication.
| Field | Description |
| --- | ----------- |
| username | Unique username |
| email | Unique email. Only accessible for the user itself. If other users receive a user element it does not contain this field. |
| password | Encoded password used for authentication. |
| subscriptionSet | Set of communities that the user has subscribed |
| studyArea | Object describing the study area that the user chose |
| avatar | String that stores which avatar the user chose |

### Community
| Field | Description |
| --- | ----------- |
| username | Unique username |
| email | Unique email. Only accessible for the user itself. If other users receive a user element it does not contain this field. |
| password | Encoded password used for authentication. |
| subscriptionSet | Set of communities that the user has subscribed |
| studyArea | Object describing the study area that the user chose |
| avatar | String that stores which avatar the user chose |


