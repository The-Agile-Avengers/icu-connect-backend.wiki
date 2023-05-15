The Code is structured into the following folders:
* Controller: Contains the Controllers with all endpoints

* Service: Contains the functionality divided into Interfaces and their implementations
* Model: definition of datatypes and their DTOs
* Repository: repository definitions for all models
* Mapper: Contains the definitions of the Mapstruct Mappers

Design Decisions
* The moduleId is the identifier of the Community DTO, while in the backend we have an additional ID.
* The email of a user is private and not visible to other users. It is only retrievable by the logged in user.
* Each user can only rate a community once.
* Contents of ICU Connect are only accessible for logged in users.
* Each service consists of an interface and at least one implementation and whenever it is used, it is referenced by the interface in order to provide flexibility.

Future Work
* Restrict possibilities for Study Area and Instructors since they currently are free text.
* Enable communities that are not course related.