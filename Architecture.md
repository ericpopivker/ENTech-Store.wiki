Infrastructure

- common utils and extensions used by other layers. Don't have business logic



Infrastructure.Tests

    .UnitTests - fast tests that don't have any dependencies

    .IntegrationTests - anything that goes to 3rd party system, slow or End to End



Core

- domain entities split into module.  Also DbContext which maps entities to DB



Services

- services 

        Internal 

        External - Customer Services    - layer on top of Internal Services that limits functionality to customer flows

        External - Admin Services    -  layer on top of Internal Services that limits functionality to store admin

        External - Super Admin Services - can match Internal services.  Include any functionality only accessible to Super Admin.



Services.Tests

    .UnitTests  - very fast tests where all dependencies are mocked (using moq)

    .IntergrationTests -   End to End tests.  Don't need to cover all cases, but need at least 1 or 2 for each Services method.



Api

    - Mapping layer between Services and JSON/Rest API

    - Shouldn't have any logic.  

    - Used by FE, IPhone app and other 3rd party clients.



Api .IntergrationTests

        -   End to End tests.  Need at least 1 or 2 for each Api method.