## Project Structure

The Code is structured into the following folders:
### Controller
The [folder controller](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/controller) contains the Controllers defining all endpoints according tho the [Rest Specification](https://docs.google.com/spreadsheets/d/1c6VtZyDrQ6QEiw271fMEst4EAd7LSmX-/edit?usp=sharing&ouid=112118728426397372698&rtpof=true&sd=true).

The controllers are split up so that each controller works with one main entity. If an entity cannot exist without being connected to another entity, it does not have its own controller, but is part of the second entity's controller. Furthermore, if the functionality within an entity is very broad, it is split into two controllers.

### Service
The [folder service](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/service) contains the functionality divided into interfaces and their implementations.
Each service consists of an interface and at least one implementation and whenever it is used, it is referenced by the interface in order to provide flexibility. This is especially needed for testing purposes, since the implementation can be replaced with Mocks or Stubs that implement the interface.

The services connect the presentation layer and the business layer. They receive DTOs as inputs and are expected to return DTOs, but their functionality is based on the business and data layer datatypes, since they also are connecting to databases.

### Model
This [folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/model) contains the definition of datatypes as the business and data layer. Furthermore, it contains the DTOs for the presentation layer. The class diagram and further specifications can be found [here](https://github.com/The-Agile-Avengers/icu-connect-backend/wiki/Entities).

The goal within the data layer is to not have circular references, as they were often the cause of errors. Therefore, if there is a relationship between to elements, it is preferred to only represent it in one of the two elements. If the other side of the relation is needed, it can be queried with JPA Queries within the repository.

### Repository
In the [repository folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/repository) the connection to the database for all models is made. The goal is to handle specific data queries within the repository, in order to reduce the data load that is transferred between backend and database. Thus it is encouraged to use JPA Queries instead of querying all data and then manipulating it within the service.

Furthermore, also with the aim to reduce data loads, it is desirable to have many endpoints with pageable requests. This allows to only query a certain number of elements per request which is extremely helpful once the database contains many elements.

### Mapper
In order to receive DTO objects from the business layer, this [folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/mapper) contains the definitions of the [Mapstruct Mappers](https://mapstruct.org). The mapper will map fields with the same names and the same datatype automatically and for the other fields it can be defined by either providing a different mapping or even calling a service to prepare the data.

### Config
This [folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/config) contains general config files, such as security related content and exception handling files.
