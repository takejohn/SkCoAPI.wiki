[SkCoAPI Wiki](https://github.com/takejohn/SkCoAPI/wiki) > **Conditions**

## Is Enabled
```
[the] CoreProtect API is[(n't| not)] (enabled|disabled)
```

|            |                              |
|:----------:|:-----------------------------|
| Since      | 0.1.0                        |
| Equivalent | `CoreProtectAPI.isEnabled()` |

Checks if the server has the CoreProtect API enabled, and false if it does not.

---

## Is Rolled Back
```skript
%coreprotectlog% is[(n't| not)] rolled back
```

|            |                                          |
|:----------:|:-----------------------------------------|
| Since      | 0.1.0                                    |
| Equivalent | `CoreProtect.ParseResult#isRolledBack()` |

Checks If the block is currently rolled back or not.

---

## Has Placed/Built
```skript
%string% has[(n't | not)] (placed|built) %block% in[ last] %timespan% [(until|till) %-timespan%]
```

|            |                              |
|:----------:|:-----------------------------|
| Since      | 0.1.0                        |
| Equivalent | `CoreProtectAPI.hasPlaced()` |

Checks if a user has already placed a block at the location within the specified time limit.

---

## Has Broken/Removed
```skript
%string% has[(n't | not)] (broken|removed) %block% in [last] %timespan% [(until|till) %-timespan%]
```

|            |                               |
|:----------:|:------------------------------|
| Since      | 0.1.0                         |
| Equivalent | `CoreProtectAPI#hasRemoved()` |

Checks if a user has already removed a block at the location within the specified time limit.

---

## Logging Succeeded
```skript
logging (succeeded|did(n't| not) fail|failed|din(n't| not) succeed)
```

|       |       |
|:-----:|:-----:|
| Since | 0.2.0 |

Checks if the log said/executed/placed/broke/container transaction/interaction effect lastly ran was successful.

---
