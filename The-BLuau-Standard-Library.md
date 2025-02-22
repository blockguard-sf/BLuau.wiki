This library reference manual describes the BLuau library. 
It also describes some of the commonly included optional components.

The library contains modules that provide access to very "generalist" functionality, allowing developers to integrate the library into their entire experience, as well as modules that provide solutions to many problems encountered in everyday programming. 
Some of these modules are explicitly designed to encourage developers to better test and optimize their code to ensure a better gaming experience for Roblox players.

In addition to the standard library, you can create and install modules created by the communities (from individual programs and modules to entire application development packages and frameworks), currently unavailable, to be seen in the next updates.

# Introduction

The “BLuau library” contains several different kinds of components.

Most of the library is made up of a collection of modules. There are many ways to dissect this collection. Some modules provide very specific interfaces to Luau, such as printing a stack trace; some provide Roblox-specific interfaces; others provide BLuau-specific interfaces.

This manual is organized “from the inside out:” it first describes the built-in functions, data types and exceptions, and finally the modules, grouped in chapters of related modules.

- [1. Introduction](https://github.com/blockguard-sf/BLuau/wiki/The-BLuau-Standard-Library)
- [2. Data Persistence](https://github.com/blockguard-sf/BLuau/wiki/Data-Persistence)
   - [2.1. rbxdss — DataStore Package for Luau](https://github.com/blockguard-sf/BLuau/wiki/rbxdss-%E2%80%94-DataStore-Package-for-Luau)
   - [2.2 authz — Authorization Package for Luau](https://github.com/blockguard-sf/BLuau/wiki/authz-%E2%80%94-Authorization-Package-for-Luau)
- [3. Generic Operating System Services](https://github.com/blockguard-sf/BLuau/wiki/Generic-Operating-System-Services)
   - [3.1. logging — Logging Package for Luau](https://github.com/blockguard-sf/BLuau/wiki/logging-%E2%80%94-Logging-Package-for-Luau)
- [4. Development Tools](https://github.com/blockguard-sf/BLuau/wiki/Development-Tools)
   - [4.1. unittest — Testing Framework for Luau
](https://github.com/blockguard-sf/BLuau/wiki/unittest-%E2%80%94-Testing-Framework-for-Luau)
   - [4.2. unittest.loader — Dynamically loading test cases](https://github.com/blockguard-sf/BLuau/wiki/unittest.loader-%E2%80%94-Dynamically-loading-test-cases)
   - [4.3. unittest.case — Defining and Executing Individual Test Cases](https://github.com/blockguard-sf/BLuau/wiki/unittest.case-%E2%80%94-Defining-and-Executing-Individual-Test-Cases)
   - [4.4. unittest.suite — Group Multiple Test Cases Together and Run](https://github.com/blockguard-sf/BLuau/wiki/unittest.suite-%E2%80%94-Group-Multiple-Test-Cases-Together-and-Run)
   - [4.5. unittest.runner — Automates the Execution of Test Suites](https://github.com/blockguard-sf/BLuau/wiki/unittest.runner-%E2%80%94-Automates-the-Execution-of-Test-Suites)
   - [4.6. profiler — Profiler Package for Luau](https://github.com/blockguard-sf/BLuau/wiki/profiler-%E2%80%94-Profiler-Package-for-Luau)

---