The application in the main branch is developed using traditional N-Layer” architecture. The next step in the development of this architecture is Clean Architecture. The code in branch kv-refactor-clean-architecture is refactored to Clean Architecture. The Clean Architecture approach (also called the Hexagonal Architecture or Onion Architecture) is based on “onion layers” wrapped around each other.

![image](https://user-images.githubusercontent.com/8188803/221581666-63297d22-fa7f-42e3-b072-0f146cd62647.png)

Roles:

    The business classes are in the inner-most layer of the circles.
    The inner-most layer should not have no significant external code e.g., NuGet packages, added to it. 
    The source code dependencies can only point inwards.
    Only the outer layer can access anything outside of the code. 
    Code in inner layers can’t reference any outer layers.

Principles of Clean Architecture:
1. Independent of any framework

The clean architecture must be able to be applied to any system, regardless of the programming language or libraries it uses. The layers must be so well separated that they can survive individually, without the need for externals.

2. Testable

The purer a function, class or module is (that is, without side effects), the easier it is to predict the result that will be obtained. Each module, both UI, database, API Rest connection, etc., must be able to be tested individually.

3. Independent user interface (UI)

One of the components that undergo constant changes is the user interface. The UI must be able to change without disrupting the entire system. If we go further, this layer should live so independently as to be disassembled and replaced by another. For example, being able to change a Mobile UI for one in console mode.

4. Database independent

As in the previous item, this layer must be so modular as to add multiple data sources and even multiple sources of the same type of data. For example, handling various databases like MySQL, PostgreSQL, Redis, etc.

5. Independent of any external element

If at some point in your system, you need a library, another system, or any element to connect, it should be easily assembled and modularized. In fact, for the system, this outer layer should be transparent.




