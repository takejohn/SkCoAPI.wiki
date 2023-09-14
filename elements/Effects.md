[SkCoAPI Wiki](https://github.com/takejohn/SkCoAPI/wiki) > **Effects**

## Test CoreProtect API
```skript
test [the] CoreProtect API
```

|            |                            |
|:----------:|:---------------------------|
| Since      | 0.1.0                      |
| Equivalent | `CoreProtectAPI#testAPI()` |

Prints out "[CoreProtect] API Test Successful." in the server console.

---

## Log Said
```skript
log [that] %string% (said|sent [the] message) %string%
```

|            |                            |
|:----------:|:---------------------------|
| Since      | 0.1.0                      |
| Equivalent | `CoreProtectAPI#logChat()` |

---

## Log Executed
```skript
log [that] %player% executed [[the] command] %string%
```

|            |                               |
|:----------:|:------------------------------|
| Since      | 0.1.0                         |
| Equivalent | `CoreProtectAPI#logCommand()` |

---

## Log Placed/Built
```skript
log [that] %string% (placed|built) %block data% at %location%
```

|            |                                 |
|:----------:|:--------------------------------|
| Since      | 0.1.0                           |
| Equivalent | `CoreProtectAPI#logPlacement()` |

Logs a block as being placed.

---

## Log Broke/Removed
```skript
log [that] %string% (broke|removed) %block data% at %location%
```

|            |                               |
|:----------:|:------------------------------|
| Since      | 0.1.0                         |
| Equivalent | `CoreProtectAPI#logRemoval()` |

Logs a block as being removed/broken, and log the block's inventory (if applicable).

---

## Log Container Transaction
```skript
log [that] %string% made [a] transaction [to [a] container] at %location%
```

|            |                                            |
|:----------:|:-------------------------------------------|
| Since      | 0.1.0                                      |
| Equivalent | `CoreProtectAPI#logContainerTransaction()` |

Logs any transactions made to a block's inventory immediately after calling the method.

---

## Log Interaction
```skript
log [that] %string% interacted [[a] block] at %location%
```

|            |                                   |
|:----------:|:----------------------------------|
| Since      | 0.1.0                             |
| Equivalent | `CoreProtectAPI#logInteraction()` |

Logs a block as having been interacted with.

---
