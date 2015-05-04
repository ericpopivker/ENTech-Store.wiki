Infrastructure

* common utils and extensions used by other layers. Don't have business logic



Infrastructure.Tests

* .UnitTests - fast tests that don't have any dependencies

* .IntegrationTests - anything that goes to 3rd party system, slow or End to End



Entities

* domain entities split into module.  Also DbContext which maps entities to DB



Services

* .Internal - Services where all logic lives
* .External.ForCustomer    - layer on top of Internal Services that limits functionality to customer flows
* .External.ForStoreAdmin  -  layer on top of Internal Services that limits functionality to store admin
* .External.ForSystemAdmin - System Admin Services - can match Internal services.  Include any functionality only accessible to Super Admin.




Services.Tests
* .UnitTests  - very fast tests where all dependencies are mocked (using moq)
* .IntergrationTests -   End to End tests.  Don't need to cover all cases, but need at least 1 or 2 for each Services method.



Api

* Web entry point and Help documentation
* .ForPartner - Controllers for Partner API
* .ForStoreAdmin - Controllers for Store Admin API
* .ForCustomer - Controllers for Customer API



* Mapping layer between Services and JSON/Rest API
* Shouldn't have any logic.  
* Used by FE, IPhone app and other 3rd party clients.

