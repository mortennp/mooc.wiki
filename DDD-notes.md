* The model and the UL is basically about communication.          
* If you change the language (the UL) you change the model and the design
* Layers: UI, Application, Domain, Infra
* Entity <=> Identity
* (Domain) Service holds behavior that does not fit into an Entity or Value Object
* Modules, high cohesion (within module) and low coupling (to other modules) – their names are part of the UL too
* An Aggregate has a Root entity which is the only entity accessible from the outside (except transient access to internals), is responsible for integrity 
* Creating of the Aggregate structure is encapsulated in a Factory (createCustomer)
* A Repository (FindCustomer, AddCustomer) sits between the Client and the Database/Infra, other Repositories, and Factories.
* Domain <-> Model <-> Code Design 
* Refactoring, Constraint, Process (aka Service?), Specification
* “Each model should have a clearly delimited border,
* and the relationships between models should be defined with
* precision.”
* Bounded Context is a superset of Module
* Continuous Integration (with a BC)
* A Context Map (Translation Map?) outlines the different BCs and the relationships between them.
* Shared Kernel, Customer-Supplier, Conformist, Separate Ways, Open Host Services, Anticorruption Layers
* Destillation, Core Domain, Generic Subdomain (Off-the-shelf, Outsourcing, Existing Model, In-house Implementation)
*  
