**Editors**: KDUser12

This article explains the new features of Bluau 1.0. Bluau 1.0 was released on February 20, 2025. 
For more details, check the [changelog](https://github.com/blockguard-sf/BLuau/blob/master/CHANGELOG/1.0.md).

## Summary – Release Highlights

BLuau 1.0 is the latest stable version of the Luau programming language library. 
The most important changes include an interactive package manager, a package loader and new features added to the library.

Warning and debug messages are managed by the [logging](https://github.com/blockguard-sf/BLuau/wiki/logging-%E2%80%94-Logging-Package-for-Luau) package which are highlighted in color to better detect potential errors. 
These messages can easily be disabled using the [logging package documentation](https://github.com/blockguard-sf/BLuau/wiki/logging-%E2%80%94-Logging-Package-for-Luau).

The new library features contain new packages to improve the development experience for developers and make certain redundant tasks easier for them.

This article does not attempt to provide a complete specification of all new features, but rather gives a practical overview. 
For details, refer to the documentation, such as the [Library Reference](https://github.com/blockguard-sf/BLuau/wiki/The-BLuau-Standard-Library). 
But note that What's News is generally not kept up to date once a feature has been fully implemented.

***

## Initial Release

Introduction of the BLuau package manager for the Luau programming language, designed for the Roblox development environment. 
This section only exists for version 1.0 of BLuau due to later versions which do not exist.

- Introduced the BLuau library manager for Luau, designed for the Roblox environment.

## New Features

### Managing library modules

BLuau uses a module management system allowing loads (functions, variable, index, etc.) but also a system making it easier to import modulesg into your codes, via a less complex and more intuitive directory. 
This makes it easy for anyone to understand how to import a module via the BLuau library.

- Load the different modules of the library with a loader internal to the project.
- Import modules into your code using BLibrairy.

### Debug system

With the [logging](https://github.com/blockguard-sf/BLuau/wiki/logging-%E2%80%94-Logging-Package-for-Luau) module which embeds functionality allowing you to display Debug messages. 
Although this functionality is not directly there for debugging, it is possible to use it in this way. 

> [!WARNING]
> Note that if you activate debug messages, you may end up with messages coming from other modules using the same system as you. 
>
> These messages cannot be removed and in the future we will make sure to change this to allow you to create your own debug level. 
> We will also try to implement debug messages with [logging](https://github.com/blockguard-sf/BLuau/wiki/logging-%E2%80%94-Logging-Package-for-Luau) as much as possible.
For example, [rbxdss](https://github.com/blockguard-sf/BLuau/wiki/rbxdss-%E2%80%94-DataStore-Package-for-Luau) uses this same system to display debug messages to inform you of what is happening when its functions are called.

## New Modules

- [logging](https://github.com/blockguard-sf/BLuau/wiki/logging-%E2%80%94-Logging-Package-for-Luau): An advanced, customizable logging system for Luau.
- [rbxdss](https://github.com/blockguard-sf/BLuau/wiki/rbxdss-%E2%80%94-DataStore-Package-for-Luau): Allows simplified and secure use of the Roblox `DataStoreService` service.
- [profiler](https://github.com/blockguard-sf/BLuau/wiki/profiler-%E2%80%94-Profiler-Package-for-Luau): Designed to measure the performance of your code.
- [authz](https://github.com/blockguard-sf/BLuau/wiki/authz-%E2%80%94-Authorization-Package-for-Luau): A permissions manager allowing you to give specific permissions to players.
- [unittest](https://github.com/blockguard-sf/BLuau/wiki/unittest-%E2%80%94-Testing-Framework-for-Luau): Allows you to unit test your code.