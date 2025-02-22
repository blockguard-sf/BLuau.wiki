**Source code:** [BlockGuard SF/authz/__init.luau](https://github.com/blockguard-sf/authz/blob/master/authz/__init.luau)

---

# authz — Authorization Package for Luau

[authz](https://github.com/blockguard-sf/BLuau/wiki/authz-%E2%80%94-Authorization-Package-for-Luau) provides an authorization system for Luau, enabling role-based access control (RBAC). It assigns and manages permissions based on player roles.


---

### Configuration

- **`Module.__groupId`**  
  The group ID used for role-based permissions.

- **`Module.__groupPermissions`**  
  A table defining the default permissions for each role.

- **`DEFAULT_PERMISSIONS_FOR_ROLES`**  
  A predefined set of permissions assigned to roles such as `"Admin"`, `"Moderator"`, and `"Player"`.

---

### Permission Management

#### config

**Syntax:**  
```lua
Module.config(groupId: number?, groupPermissions: table?): table | (boolean & table)
```

**Description:**  
Configures the authorization module by setting the group ID and a permissions table.

- **Parameters:**
  - **groupId** (optional): The ID of the group to use for role-based permissions.
  - **groupPermissions** (optional): A table defining the permissions for each role.

- **Returns:**
  - A table containing the current configuration.
  - Returns `false` along with the configuration table if invalid values are provided.

- **Errors:**
  - Logs a warning if invalid values are provided.

---

#### assignPermissionsFromGroup

**Syntax:**  
```lua
Module:assignPermissionsFromGroup(player: Player): ()
```

**Description:**  
Assigns permissions to a player based on their role in the specified group.

- **Parameters:**
  - **player** (_Player_): The player to whom permissions will be assigned.

- **Behavior:**
  - Retrieves the player's role in the specified group.
  - Assigns permissions based on the predefined role-based permission table.

- **Usage Example:**
  ```lua
  local player = game.Players:GetPlayerFromUserId(123456)
  Authz:assignPermissionsFromGroup(player)
  ```

---

#### addPermission

**Syntax:**  
```lua
Module:addPermission(player: Player, permission: any): boolean
```

**Description:**  
Adds a specific permission to a player.

- **Parameters:**
  - **player** (_Player_): The player to whom the permission will be added.
  - **permission** (_any_): The permission string or identifier.

- **Returns:**
  - `true` if the operation is successful.
  - `false` if the operation fails.

- **Errors:**
  - Logs a warning if adding the permission fails.

---

#### removePermission

**Syntax:**  
```lua
Module:removePermission(player: Player, permission: any): boolean
```

**Description:**  
Removes a specific permission from a player.

- **Parameters:**
  - **player** (_Player_): The player from whom the permission will be removed.
  - **permission** (_any_): The permission string or identifier.

- **Returns:**
  - `true` if the operation is successful.
  - `false` if the operation fails.

- **Errors:**
  - Logs a warning if removing the permission fails.

---

#### getPermission

**Syntax:**  
```lua
Module:getPermission(player: Player): table
```

**Description:**  
Retrieves the list of permissions assigned to a player.

- **Parameters:**
  - **player** (_Player_): The player whose permissions will be retrieved.

- **Returns:**
  - A table containing the permissions currently assigned to the player.

---

### Example Usage

```lua
local Authz = require(authz.__init)

-- Configure the system with a group ID and default permissions
Authz.config(123456, {
    ["Admin"] = { "ban_player", "kick_players", "manage_game" },
    ["Moderator"] = { "kick_players", "mute_players" },
    ["Player"] = { "play_game" },
})

local player = game.Players:GetPlayerFromUserId(789012)

-- Automatically assign permissions based on the player's group role
Authz:assignPermissionsFromGroup(player)

-- Manually add a permission
Authz:addPermission(player, "edit_map")

-- Retrieve player permissions
local playerPermissions = Authz:getPermission(player)
print("Player Permissions:", playerPermissions)

-- Remove a permission
Authz:removePermission(player, "edit_map")
```

---

### Error Handling

- **config:** Logs a warning if invalid parameters are provided.
- **addPermission** and **removePermission:** Log warnings if the operation fails.
- If an invalid player object is provided, permission operations may fail.
