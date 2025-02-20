This library reference manual describes the BLuau library. 
It also describes some of the commonly included optional components.

The library contains modules that provide access to very "generalist" functionality, allowing developers to integrate the library into their entire experience, as well as modules that provide solutions to many problems encountered in everyday programming. 
Some of these modules are explicitly designed to encourage developers to better test and optimize their code to ensure a better gaming experience for Roblox players.

In addition to the standard library, you can create and install modules created by the communities (from individual programs and modules to entire application development packages and frameworks), currently unavailable, to be seen in the next updates.

# Introduction

The “BLuau library” contains several different kinds of components.

Most of the library is made up of a collection of modules. There are many ways to dissect this collection. Some modules provide very specific interfaces to Luau, such as printing a stack trace; some provide Roblox-specific interfaces; others provide BLuau-specific interfaces.

This manual is organized “from the inside out:” it first describes the built-in functions, data types and exceptions, and finally the modules, grouped in chapters of related modules.

# Data Persistence

## rbxdss — DataStore Package for Luau

**Source code:** [BLuau/Libraries/rbxdss.luau](https://github.com/blockguard-sf/BLuau/blob/master/BLuau/Libraries/rbxdss.luau)

***

[rbxdss](#rbxdss--datastore-package-for-luau) is a simple and secure interface to Luau's DataStoreService.

If the [API service access](https://create.roblox.com/docs/cloud-services/data-stores#enable-studio-access) setting is not enabled then the module will not work just like the DataStoreService. 
It will therefore be useless to call a function of the module and will return an error if it is called.

> [!WARNING]
> The server can only access data stores through. Attempting client-side access in a causes an error.

##### rbxdss:**SetAsync**(_player, datastore, objectValue_)
> Asynchronously saves data for a specific player in the given DataStore.

- **Parameters**:
   - **player** (_[player](https://create.roblox.com/docs/reference/engine/classes/Player)_) – The player whose data will be saved.
   - **datastore** (_[string](https://create.roblox.com/docs/luau/strings)_) – The name of the DataStore which is the directory where the data you want to save will be located.
   - **objectValue** (_[any]()_) – Value that we want to save (can be any type of value).

The value that is returned by [SetAsync()](#rbxdsssetasyncplayer-datastore-objectvalue) is a [boolean](https://create.roblox.com/docs/luau/booleans), which corresponds to the result of the execution of the function, it therefore returns `true` if the function was executed successfully and `false` if a problem occurred.

It is therefore not necessary to assign a variable to the returned value of the function, which uses the `pcall()` method to be able to continue executing the program even after an error.

##### rbxdss:**GetAsync**(_player, datastore_)
> Asynchronously retrieves data for a specific player from the given DataStore.

- **Parameters**:
   - **player** (_[player](https://create.roblox.com/docs/reference/engine/classes/Player)_) – The player whose data will be retrieve.
   - **datastore** (_[string](https://create.roblox.com/docs/luau/strings)_) – The name of the DataStore which is the directory where the data you want to recover is located.

The value that is returned by [GetAsync()](#rbxdssgetasyncplayer-datastore) is the data you want to retrieve only if the function was executed successfully, otherwise it will return `False` and an error message.

Example showing basic use of [rbxdss](#rbxdss--datastore-package-for-luau):

```lua
local Players = game:GetService("Players")

-- Importing the BLuau Library into the code
local BLuau = require(game:GetService("ReplicatedStorage"):WaitForChild("BLuau_Rojo").BLibraries)
local rbxdss = BLuau.rbxdss -- Recovering the `rbxdss` module

Players.PlayerAdded:Connect(function(player)
   -- Retrieving data from the `YOUR_DATASTORE` datastore
   local data = rbxdss:GetAsync(player, "YOUR_DATASTORE")
   print(data) -- Displaying data retrieved from the player
end)

Players.PlayerRemoving:Connect(function(player)
   -- Saving player data from the `YOUR_DATASTORE` datastore
   rbxdss:SetAsync(player, "YOUR_DATASTORE", "YOUR_DATA")
end)
```