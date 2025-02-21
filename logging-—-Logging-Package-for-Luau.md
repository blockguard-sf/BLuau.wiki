**Source code:** [BLuau/Libraries/logging/__init.luau](https://github.com/blockguard-sf/BLuau/blob/master/BLuau/Libraries/logging/__init.luau)

***

[logging](#logging--logging-package-for-luau) provides a complete logging system for Luau, allowing developers to record messages with different priority levels, configure logger behavior, and validate log levels within the Roblox environment.


##### logging.**config**(_logger, levelName_)
> Configures the logging module with the specified parameters.

- **Parameters**:
  - **logger** (_[boolean](https://create.roblox.com/docs/luau/booleans)_) – Enables (`true`) or disables (`false`) additional logging features.
  - **levelName** (_[string](https://create.roblox.com/docs/luau/strings)_) – Defines the minimum log level from which messages will be processed.

Returns a configuration table if the setup is successful, or `false` if the parameters are invalid.

##### logging.**log**(_message, levelName_)
> Records a message with the specified log level.

- **Parameters**:
  - **message** (_[string](https://create.roblox.com/docs/luau/strings)_) – The message to be recorded.
  - **levelName** (_[string](https://create.roblox.com/docs/luau/strings)_) – The priority level of the message.

Returns a table containing the log information.

##### logging.**__addLevel**(_level, index, autoCorrect_)
> Adds a new log level to the system.

- **Parameters**:
  - **level** (_[string](https://create.roblox.com/docs/luau/strings)_) – Name of the new log level.
  - **index** (_[number](https://create.roblox.com/docs/luau/numbers)_) – Numeric priority of the level.
  - **autoCorrect** (_[boolean](https://create.roblox.com/docs/luau/booleans)_, optional) – Automatically adjusts the priority in case of conflict.

Returns `true` if the new level is successfully added, otherwise `false`.

##### logging.**getLog**()
> Retrieves the log entries stored in the Logger module.

##### logging.**clear**()
> Clears all recorded log entries.
