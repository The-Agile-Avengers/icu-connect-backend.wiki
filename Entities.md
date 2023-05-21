The backend works with multiple entities and this page describes the individual entities and their connections. They represent the business logic layer.

This page describes the following entities defined in the backend:
* [User](#user)
* [Community](#community)
* [Post](#post)
* [Comment](#comment)
* [Rating](#rating)
* [File](#file)
* [StudyArea](#studyarea)
* [Instructor](#instructor)

The following class diagram shows the entities, their fields and the connections between the entities: 
![DataModel](https://github.com/The-Agile-Avengers/icu-connect-backend/assets/34037861/1608011a-389f-4385-a9b8-111b70b725bd)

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
The community entity describes the real-world object of a University Course.
| Field | Description |
| --- | ----------- |
| moduleID | represents the unique identifier which is defined by the university and can be found in the course catalogue. |
| name | Is also defined by the university and can be found in the course catalogue. |
| ECTS | represents the ECTS awarded by the university if the course is successfully completed. This is defined in the course catalogue. |
| Instructor | Object describing the Professor that is teaching the course |

### Post
A post is a form of interaction. It is connected to a community and it is created by a user. After creation it is visible to all other users.
| Field | Description |
| --- | ----------- |
| creator | The user that created the post |
| community | The community that the post is about |
| creation | Time when the post was created |
| title | short summary of the post |
| text | content of the post |

### Comment
A comment is connected to a post and it is created by users and after creation it is visible to all other users.
| Field | Description |
| --- | ----------- |
| creator | The user that created the comment |
| post | The post that the comment is about |
| creation | Time when the post was created |
| text | content of the comment |

### Rating
A rating object is used to express a user's opinion on a course divided into three aspects, teaching, content and workload. 
| Field | Description |
| --- | ----------- |
| creator | The user that created the rating |
| creation | Time when the comment was created |
| community | The community that the post is about |
| teaching | Score for the teaching style between 0-5 |
| content | Score for the lecture content between 0-5 |
| workload | Score for the required workload between 0-5 |
| text | text explaining the given scores or containing additional comments |
| thumbsUp | set of people who have liked the rating |

### File
The file object stores the information, such as location of an uploaded file.
| Field | Description |
| --- | ----------- |
| creator | The user that uploaded the file |
| creation | Time when the file was uploaded |
| community | The community that the file is about |
| filePath | Path to where the file is stored |
| fileName | Name of the file |

### StudyArea
The study area is an object that represents the different study fields and each user chooses one. In further developments, this could take on more functionality.
| Field | Description |
| --- | ----------- |
| name | Name of the study area |

### Instructor
The instructor is an object that represents a person teaching at university, such as a professor. It is connected to a community. In further developments, this could take on more functionality.
| Field | Description |
| --- | ----------- |
| name | name of the instructor |

