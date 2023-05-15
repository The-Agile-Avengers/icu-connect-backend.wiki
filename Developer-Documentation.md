## Project Structure

The Code is structured into the following folders:
### Controller
The folder controller contains the Controllers defining all endpoints according tho the [Rest Specification](https://docs.google.com/spreadsheets/d/1c6VtZyDrQ6QEiw271fMEst4EAd7LSmX-/edit?usp=sharing&ouid=112118728426397372698&rtpof=true&sd=true).

The controllers are split up so that each controller works with one main entity. If an entity cannot exist without being connected to another entity, it does not have its own controller, but is part of the second entity's controller. Furthermore, if the functionality within an entity is very broad, it is split into two controllers.

### Service
The folder service contains the functionality divided into interfaces and their implementations.


### Model
definition of datatypes and their DTOs
### Repository
repository definitions for all models
### Mapper
Contains the definitions of the Mapstruct Mappers


## Design Decisions
* Each service consists of an interface and at least one implementation and whenever it is used, it is referenced by the interface in order to provide flexibility.