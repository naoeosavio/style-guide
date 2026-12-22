# Lua — Language Reference

## File Extensions

| Purpose | Extension |
|---------|-----------|
| Source  | `.lua`    |
| Tests   | `_test.lua` |

## Special Files

| Filename   | Purpose                                              |
|-------------|---------------------------------------------------------|
| `type.lua` | Primary table/class shape for the folder             |
| `init.lua` | Module entry point (like `index.ts` / `mod.rs`)      |

```
src/
  Player/
    type.lua
    init.lua
    movement.lua
    movement_test.lua
    inventory.lua
    inventory_test.lua
```

## Naming

| Element              | Convention    | Example              |
|------------------------|----------------|------------------------|
| Local variables      | `snake_case`  | `player_score`       |
| Functions            | `snake_case`  | `calculate_score()`  |
| Module tables        | `CamelCase`   | `PlayerCharacter`    |
| Type-like tables     | `CamelCase`   | `GameState`          |
| Constants            | `UPPER_SNAKE` | `MAX_PLAYERS`        |
| Files / folders      | `snake_case`  | `game_state.lua`     |

**Always use `local`.** No globals except for the final module `return`.

## Import Ordering

```lua
-- 1. Standard / built-in Lua libraries
local math   = require("math")
local string = require("string")

-- 2. External dependencies
local json = require("dkjson")

-- 3. Internal modules
local Player   = require("Player.type")
local movement = require("Player.movement")
```

## Doc Comments (LDoc / `---`)

Required on all public functions returned by a module:

```lua
--- This function moves the player by a delta.
-- @param player  table  The player to move.
-- @param dx      number Horizontal delta.
-- @param dy      number Vertical delta.
-- @return        table  Updated player position.
local function move_player(player, dx, dy)
  -- ...
end
```

## Constants

```lua
local MAX_PLAYERS   = 4
local DEFAULT_SPEED = 5.0
```

## Error Handling

Functions that can fail return `nil, err` (the standard Lua convention) —
callers must check, never assume success:

```lua
--- This function loads a player save file.
-- @param path  string
-- @return      table|nil, string|nil  Player data, or nil + error message.
local function load_player(path)
  local file, err = io.open(path, "r")
  if file == nil then
    return nil, "failed to open save file: " .. err
  else
    -- ... parse and return the table
  end
end

-- Bad — error silently dropped
local player = load_player(path)

-- Good — checked
local player, err = load_player(path)
if player == nil then
  error("could not load player: " .. err)
else
  -- use player
end
```

Wrap calls that can raise (third-party libraries, risky parsing) in
`pcall`/`xpcall` rather than letting an uncaught error crash the caller:

```lua
local ok, result = pcall(risky_parse, raw_input)
if ok == false then
  return nil, "parse failed: " .. result
else
  return result
end
```

## "Classes" via Metatables (`type.lua`)

```lua
-- src/Player/type.lua
local Player = {}
Player.__index = Player

--- This function creates a new Player instance.
-- @param id    number Unique player identifier.
-- @param name  string Display name.
-- @return      table  New Player instance.
function Player.new(id, name)
  local self = setmetatable({}, Player)
  self.id        = id
  self.name      = name
  self.score     = 0
  self.is_alive  = true
  return self
end

return Player
```

## Modules (files as tables)

Each file returns a plain table of functions. The table is a local `M`:

```lua
-- movement.lua
local M = {}

--- This function moves the player by a delta.
-- @param player  table
-- @param dx      number
-- @param dy      number
function M.move_player(player, dx, dy)
  player.x = player.x + dx
  player.y = player.y + dy
end

return M
```

## Entry Point (`init.lua`)

```lua
-- src/Player/init.lua
local Player    = require("Player.type")
local movement  = require("Player.movement")
local inventory = require("Player.inventory")

Player.move        = movement.move_player
Player.add_item    = inventory.add_item
Player.remove_item = inventory.remove_item

return Player
```

## Tests

Test file lives beside the source: `movement_test.lua`.
Group tests by function using comment section headers:

```lua
-- movement_test.lua
local movement = require("Player.movement")

-- --- move_player ---

local function test_move_player_positive_delta()
  -- ...
  assert(player.x == 5, "expected x=5")
end

local function test_move_player_clamps_bounds()
  -- ...
end

-- --- teleport_player ---

local function test_teleport_player_sets_exact_position()
  -- ...
end

-- Run all
test_move_player_positive_delta()
test_move_player_clamps_bounds()
test_teleport_player_sets_exact_position()

print("movement_test: all passed")
```
