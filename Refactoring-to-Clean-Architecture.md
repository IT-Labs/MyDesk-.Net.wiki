The application in the main branch is developed using traditional N-Layer” architecture. The next step in the development of this architecture is Clean Architecture. The code in branch kv-refactor-clean-architecture is refactored to Clean Architecture. The Clean Architecture approach (also called the Hexagonal Architecture or Onion Architecture) is based on “onion layers” wrapped around each other.

![image](https://user-images.githubusercontent.com/8188803/221581666-63297d22-fa7f-42e3-b072-0f146cd62647.png)

Roles:

    The business classes are in the inner-most layer of the circles.
    The inner-most layer should not have no significant external code e.g., NuGet packages, added to it. 
    The source code dependencies can only point inwards.
    Only the outer layer can access anything outside of the code. 
    Code in inner layers can’t reference any outer layers.

MyDesk with Clean Architecture:


