The Code is structured into the following folders:
* Controller: Contains the Controllers with all endpoints

* Service: Contains the functionality divided into Interfaces and their implementations
* Model: definition of datatypes and their DTOs
* Repository: repository definitions for all models
* Mapper: Contains the definitions of the Mapstruct Mappers

Design Decisions
* Each service consists of an interface and at least one implementation and whenever it is used, it is referenced by the interface in order to provide flexibility.
