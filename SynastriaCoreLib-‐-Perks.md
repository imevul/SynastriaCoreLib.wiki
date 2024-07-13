The Perks module contains all functions related to player perks.

## GetPoints
```lua
SynastriaCoreLib.Perks.GetPoints() -> int
```
Get how many points the player has per category.

## GetAll
```lua
SynastriaCoreLib.Perks.GetAll() -> table
```
Returns a table of all perks.

## GetAllSets
```lua
SynastriaCoreLib.Perks.GetAllSets() -> table
```
Returns a table containing all perk sets.

## GetAllTaskHeaders
```lua
SynastriaCoreLib.Perks.GetAllTaskHeaders() -> table
```
Returns a table containing all task headers.

## GetAllTasks
```lua
SynastriaCoreLib.Perks.GetAllTasks() -> table
```
Returns a table containing all perk tasks.

## GetActiveTasks
```lua
SynastriaCoreLib.Perks.GetActiveTasks() -> table
```
Returns a table containing all active perk tasks.

| Field           | Type   | Description                                                      |
|-----------------|--------|------------------------------------------------------------------|
| cat             | int    | The perk category ID                                             |
| perkId          | int    | The perk ID                                                      |
| perk            | table  | The relevant information from Perks.GetAll() for this perk       |
| perkName        | string | The name of the perk                                             |
| perkNameColored | string | Tha nem of the perk, colored according to category (if possible) |
| perkLevel       | int    | The level / rank of the perk                                     |
| taskId          | int    | The id of the task to unlock the next rank                       |
| task            | table  | The relevant information from Perks.GetAllTasks() for this task  |
| text            | string | Colorized task description, with objectives                      |
| progress        | int    | Current task progress                                            |

## GetPerkTaskText
```lua
SynastriaCoreLib.Perks.GetPerkTaskText(int: perkId, table: task) -> string
```
Returns the colorized task text, with objectives, for the specified perk and task.

## GetActiveTasksText
```lua
SynastriaCoreLib.Perks.GetActiveTasksText() -> table
```
Returns a table containing the result of Perk.GetPerkTaskText() for all active tasks.

## GetAcquired
```lua
SynastriaCoreLib.Perks.GetAcquired() -> Iterator
```
Returns an iterator for use in `for .. in` for all acquired perks.

## IsActive
```lua
SynastriaCoreLib.Perks.IsActive(int: perkId) -> bool
```
Check if a perk is active.

## HasPerk
```lua
SynastriaCoreLib.Perks.HasPerk(int: perkId) -> bool
```
Check if the player has unlocked a specific perk.

## GetTaskProgress
```lua
SynastriaCoreLib.Perks.GetTaskProgress(int: pivotId) -> int
```
Returns the current task progress. The pivotId is returned from Perks.GetAssign1()

## GetLimit
```lua
SynastriaCoreLib.Perks.GetLimit(int: perkId) -> ?
```

## GetOptions
```lua
SynastriaCoreLib.Perks.GetOptions(int: perkId) -> table
```
Returns a table with togglable options for the specified perk, if any.

## GetOptionsInfo
```lua
SynastriaCoreLib.Perks.GetOptionsInfo(int: perkId, int: optionId) -> table
```
Returns a table with more info about a specific option.

## GetAssign1
```lua
SynastriaCoreLib.Perks.GetAssign1(int: perkId) -> int
```
Get the relevant pivotId for the current task for a perk.

## GetAssign2
```lua
SynastriaCoreLib.Perks.GetAssign2(int: perkId) -> int
```
