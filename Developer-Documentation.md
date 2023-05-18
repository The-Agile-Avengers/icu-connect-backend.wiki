## Project Structure

The Code is structured into the following folders:
### Controller
The [folder controller](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/controller) contains the Controllers defining all endpoints according tho the [Rest Specification](https://docs.google.com/spreadsheets/d/1c6VtZyDrQ6QEiw271fMEst4EAd7LSmX-/edit?usp=sharing&ouid=112118728426397372698&rtpof=true&sd=true).

The controllers are split up so that each controller works with one main entity. If an entity cannot exist without being connected to another entity, it does not have its own controller, but is part of the second entity's controller. Furthermore, if the functionality within an entity is very broad, it is split into two controllers.

### Service
The [folder service](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/service) contains the functionality divided into interfaces and their implementations.
Each service consists of an interface and at least one implementation and whenever it is used, it is referenced by the interface in order to provide flexibility.

### Model
This [folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/model) contains the definition of datatypes as the business and data layer. Furthermore, it contains the DTOs for the presentation layer. The class diagram and further specifications can be found [here](https://github.com/The-Agile-Avengers/icu-connect-backend/wiki/Entities).

### Repository
In the [repository folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/repository) the connection to the database for all models is made.

### Mapper
In order to receive DTO objects from the business layer, this [folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/mapper) contains the definitions of the Mapstruct Mappers. 

### Config
This [folder](https://github.com/The-Agile-Avengers/icu-connect-backend/tree/development/src/main/java/com/agileavengers/icuconnectbackend/config) contains general config files, such as security related content and exception handling files.
