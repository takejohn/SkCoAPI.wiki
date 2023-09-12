[SkCoAPI Wiki](https://github.com/takejohn/SkCoAPI/wiki) > **Expressions**

## API Version
```skript
[the] CoreProtect API['s] version
[the] version of CoreProtect API
```

|             |                               |
|:-----------:|:------------------------------|
| Since       | 0.1.0                         |
| Return Type | Integer                       |
| Equivalent  | `CoreProtectAPI.APIVersion()` |

The version of CoreProtect API.

---

## User/Player Name
```skript
[the] (user|player) name
```

|                  |                                                                        |
|:----------------:|:-----------------------------------------------------------------------|
| Since            | 0.1.0                                                                  |
| Usable in events | `CoreProtect logging`                                                  |
| Return Type      | Text                                                                   |
| Equivalent       | `CoreProtectPreLogEvent#getUser()`, `CoreProtectPreLogEvent#setUser()` |

The name of the user under which this action will be logged.  
The value can be changed.  
It can be referred as `event-string`, which only the getter is provided.

---

## Lookup
```skript
lookup [action] (data|logs) in [last] %timespan% [for %strings%] [except for %strings%] [on %objects%] [except on %objects%] [with ([an] action|actions) %integers%] [in radius %integer%] [at %location%]
```

|             |                                                                                            |
|:-----------:|:-------------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                      |
| Return type | CoreProtect Log                                                                            |
| Equivalent  | Every element of `CoreProtectAPI.performLookup()` parsed by `CoreProtectAPI.parseResult()` |

Performs a lookup.  
Objects specified with `on` and `expect on` can be Entity Types, Item Types or Block Data.

---

## Rollback
```skript
rollback [action] (data|logs) in [last] %timespan% [for %strings%] [except for %strings%] [on %objects%] [except on %objects%] [with ([an] action|actions) %integers%] [in radius %integer%] [at %location%]
```

|             |                                                                                              |
|:-----------:|:---------------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                        |
| Return type | CoreProtect Log                                                                              |
| Equivalent  | Every element of `CoreProtectAPI.performRollback()` parsed by `CoreProtectAPI.parseResult()` |

Performs a rollback.  
Must be called async.  
Objects specified with `on` and `expect on` can be Entity Types, Item Types or Block Data.

---

## Restore
```skript
restore [action] (data|logs) in [last] %timespan% [for %strings%] [except for %strings%] [on %objects%] [except on %objects%] [with ([an] action|actions) %integers%] [in radius %integer%] [at %location%]
```

|             |                                                                                             |
|:-----------:|:--------------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                       |
| Return type | CoreProtect Log                                                                             |
| Equivalent  | Every element of `CoreProtectAPI.performRestore()` parsed by `CoreProtectAPI.parseResult()` |

Performs a restore.  
Objects specified with `on` and `expect on` can be Entity Data, Entity Types, Item Types or Block Data.

---

## Lookup Block
```skript
lookup [action] (data|logs) on %block% in [last] %timespan%
```

|             |                                                                                          |
|:-----------:|:-----------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                    |
| Return type | CoreProtect Log                                                                          |
| Equivalent  | Every element of `CoreProtectAPI.blockLookup()` parsed by `CoreProtectAPI.parseResult()` |

Performs a full lookup on a single block.

---

## Lookup Sessions
```skript
lookup session[s] [(data|logs)] for %string% in[ last] %timespan%
```

|             |                                                                                            |
|:-----------:|:-------------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                      |
| Return type | CoreProtect Log                                                                            |
| Equivalent  | Every element of `CoreProtectAPI.sessionLookup()` parsed by `CoreProtectAPI.parseResult()` |

Performs a session lookup on a single player.

---

## Lookup Queue
```skript
lookup [consumer] queue on %block%
```

|             |                                                                                          |
|:-----------:|:-----------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                    |
| Return type | CoreProtect Log                                                                          |
| Equivalent  | Every element of `CoreProtectAPI.queueLookup()` parsed by `CoreProtectAPI.parseResult()` |

Searches the consumer queue for changes on a block not yet saved in the database.

---

## Block Coordinate
```skript
[the] block ((x|y|z)(-| )(coord[inate]|pos[ition]|loc[ation])|altitude)[s] of %coreprotectlogs%
%coreprotectlogs%'[s] block ((x|y|z)(-| )(coord[inate]|pos[ition]|loc[ation])|altitude)[s]
```

|             |                                                                                                               |
|:-----------:|:--------------------------------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                                         |
| Return type | Integer                                                                                                       |
| Equivalents | `CoreProtectAPI.ParseResult#getX()`, `CoreProtectAPI.ParseResult#getY()`, `CoreProtectAPI.ParseResult#getZ()` |

The X/Y/Z coordinate of the block.  
`block altitude` is an alias of `block y-coordinate`.

---

## Block Type
```skript
[the] block type[s] of %coreprotectlogs%
%coreprotectlogs%'[s] block type[s]
```

|             |                                                      |
|:-----------:|:-----------------------------------------------------|
| Since       | 0.1.0                                                |
| Return type | Item Type                                            |
| Equivalent  | `new ItemType(CoreProtectAPI.ParseResult#getType())` |

The Material of the block.

---

## Logged Block Data
```skript
[the] logged block data[s] of %coreprotectlogs%
%coreprotectlogs%'[s] logged block data[s]
```

|             |                                             |
|:-----------:|:--------------------------------------------|
| Since       | 0.1.0                                       |
| Return type | Block Data                                  |
| Equivalent  | `CoreProtectAPI.ParseResult#getBlockData()` |

The BlockData of the block.

---

## Player Name
```skript
[the] (player|user) name[s] of %coreprotectlogs%
%coreprotectlogs%'[s] (player|user) name[s]
```

|             |                                          |
|:-----------:|:-----------------------------------------|
| Since       | 0.1.0                                    |
| Return type | Text                                     |
| Equivalent  | `CoreProtectAPI.ParseResult#getPlayer()` |

The username as a string.

---

## Timestamp
```skript
[the] timestamp[s] of %coreprotectlogs%
%coreprotectlogs%'[s] timestamp[s]
```

|             |                                             |
|:-----------:|:--------------------------------------------|
| Since       | 0.1.0                                       |
| Return type | Number                                      |
| Equivalent  | `CoreProtectAPI.ParseResult#getTimestamp()` |

The time of the action as UNIX timestamp.

---

## Date
```skript
[the] date[s] of %coreprotectlogs%
%coreprotectlogs%'[s] date[s]
```

|             |                                                                           |
|:-----------:|:--------------------------------------------------------------------------|
| Since       | 0.1.0                                                                     |
| Return type | Date                                                                      |
| Equivalent  | `new ch.njol.skript.util.Date(CoreProtectAPI.ParseResult#getTimestamp())` |

The time of the action.

---

## Action ID
```skript
[the] action ID[s] of %coreprotectlogs%
%coreprotectlogs%'[s] action ID[s]
```

|             |                                            |
|:-----------:|:-------------------------------------------|
| Since       | 0.1.0                                      |
| Return type | Integer                                    |
| Equivalent  | `CoreProtectAPI.ParseResult#getActionId()` |

Get the action ID. (0=removed, 1=placed, 2=interaction)

---

## Action String
```skript
[the] action[ (string|text)][s] of %coreprotectlogs%
%coreprotectlogs%'[s] action[ (string|text)][s]
```

|             |                                                |
|:-----------:|:-----------------------------------------------|
| Since       | 0.1.0                                          |
| Return type | Text                                           |
| Equivalent  | `CoreProtectAPI.ParseResult#getActionString()` |

Get the action as a string. (Removal, Placement, Interaction)

---

## Logged World Name
```skript
[the] logged world name[s] of %coreprotectlogs%
%coreprotectlogs%'[s] logged world name[s]
```

|             |                                          |
|:-----------:|:-----------------------------------------|
| Since       | 0.1.0                                    |
| Return type | Text                                     |
| Equivalent  | `CoreProtectAPI.ParseResult#worldName()` |

The name of the world the block is located in.

---

## Logged World
```skript
[the] logged world[s] of %coreprotectlogs%
%coreprotectlogs%'[s] logged world[s]
```

|             |                                                           |
|:-----------:|:----------------------------------------------------------|
| Since       | 0.1.0                                                     |
| Return type | World                                                     |
| Equivalent  | `Bukkit.getWorld(CoreProtectAPI.ParseResult#worldName())` |

The world the block is located in.

---

## Block Location
```skript
[the] block (location|position)[s] of %coreprotectlogs%
%coreprotectlogs%'[s] block (location|position)[s]
```

|             |                                                                                                                                                                                   |
|:-----------:|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Since       | 0.1.0                                                                                                                                                                             |
| Return type | Location                                                                                                                                                                          |
| Equivalent  | `new Location(Bukkit.getWorld(CoreProtectAPI.ParseResult#worldName()), CoreProtectAPI.ParseResult#getX(), CoreProtectAPI.ParseResult#getY(), CoreProtectAPI.ParseResult#getZ());` |

The location of the block.

---
