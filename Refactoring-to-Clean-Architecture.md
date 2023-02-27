The application in the main branch is developed using traditional N-Layer” architecture. The next step in the development of this architecture is Clean Architecture. The code in branch kv-refactor-clean-architecture is refactored to Clean Architecture. The Clean Architecture approach (also called the Hexagonal Architecture or Onion Architecture) is based on “onion layers” wrapped around each other.


![image](https://user-images.githubusercontent.com/8188803/221581666-63297d22-fa7f-42e3-b072-0f146cd62647.png)


Roles:

    The business classes are in the inner-most layer of the circles.
    The inner-most layer should not have no significant external code e.g., NuGet packages, added to it. 
    The source code dependencies can only point inwards.
    Only the outer layer can access anything outside of the code. 
    Code in inner layers can’t reference any outer layers.

Microsoft Clean Architecture:
https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures#clean-architecture

MyDesk with Clean Architecture:


![MyDeskDiagram](https://user-images.githubusercontent.com/8188803/221590234-4a6f0086-792d-43c6-a7f5-94abe0d2b93e.jpg)


Everything is implemented as expected except fitting the EF Core DbContext into the Clean Architecture. Clean Architecture says that the database should be on the outer ring, with interfaces for access. The problem is there is no simple interface that you can use for the application’s DbContext. My solution was to put the EF Core (DB layer) right after the inner circle holding the entity classes. That breaks one of the key rules of the Clean Architecture, but other than that it works fine. But for other external services, such as an external email service, I would follow the Clean Architecture rules and add an interface in the inner (Domain) circle, and register the service using DI.

