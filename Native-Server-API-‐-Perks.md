Still partially unconfirmed. Most are probably not intended for use.

# Variables
## PerkMgrPoints
???

# Tables
## PerkMgrPerks
Contains all perks.

| Key         | Value            |
|-------------|------------------|
| int: perkId | table: perk data |

### Perk data
| Field   | Type   | Description                                                    |
|---------|--------|----------------------------------------------------------------|
| options | int    | (Unconfirmed) Bitmask for which options are active on the perk |
| id      | int    | Perk ID                                                        |
| levels  | table  | Info about perk level amounts (see below)                      |
| unlock  | int    | (Unconfirmed) Unlock requirement. Maybe task or pivot ID?      |
| desc    | string | Perk text, with placeholders                                   |
| flags   | int    | Perk flags bitmask. Internal use                               |
| sg      | int    | ?                                                              |
| name    | string | Perk name                                                      |
| cat     | int    | Perk category ID                                               |
| info    | int    | ?                                                              |
| sort    | int    | (Unconfirmed) Perk sort order?                                 |
| icon    | int    | Perk icon ID                                                   |
| req     | int    | ?                                                              |

### Perk levels
A list of tables containing:

| Field   | Type  | Description |
|---------|-------|-------------|
| amounts | table |             |

### Perk level amounts
| Key        | Value                        |
|------------|------------------------------|
| int: level | float: amount for that level |

## PerkMgrSets
Contains a list of all perk sets (table).

### Perk Set data
| Field | Type   | Description                         |
|-------|--------|-------------------------------------|
| perks | table  | List of perkIds included in the set |
| id    | int    | The Perk Set ID                     |
| name  | string | The name of the Perk Set            |
| bonus | table  | A list of bonues granted by the set |

### Perk Set Bonus
| Field   | Type   | Description                                                               |
|---------|--------|---------------------------------------------------------------------------|
| amounts | table  | A list of amounts (int). Most likely used in the description placeholders |
| count   | int    | How many perks in the set are required for this bonus                     |
| desc    | string | Bonus text description, with placeholders                                 |

## PerkMgrTaskHeader
A list of headers / categories for the perk tasks (table).

| Field | Type   | Description              |
|-------|--------|--------------------------|
| id    | int    | Header ID                |
| text  | string | Header name / text       |
| flags | int    | Bitmask for header flags |

## PerkMgrTaskAll
A list of all perk tasks (table).

| Field  | Type   | Description                                |
|--------|--------|--------------------------------------------|
| flags  | int    | Bitmask of task flags                      |
| req0   | int    | Placeholder value for the task             |
| header | int    | Task header ID                             |
| req1   | int    | Placeholder value for the task             |
| id     | int    | Task ID                                    |
| text   | string | Task text / description, with placeholders |
| req3   | int    | Placeholder value for the task             |
| req2   | int    | Placeholder value for the task             |

# Functions
## GetPerkActive
```lua
GetPerkActive(int: perkId) -> bool
```

## GetPerkAcquired
```lua
GetPerkAcquired(int: perkId) -> bool
```

## GetPerkTaskProg
```lua
GetPerkTaskProg(int: perkId) -> int
```

## GetPerkTaskAssign1
```lua
GetPerkTaskAssign1(int: perkId) -> int
```

## GetPerkTaskAssign2
```lua
GetPerkTaskAssign2(int: perkId) -> int
```

## GetPerkLimit
```lua
GetPerkLimit(int: perkId) -> int
```

## GetPerkOptionsInfo
```lua
GetPerkOptionsInfo(int: perkId, int: optionId) -> ?
```

## ~~SetPerkActive~~
```lua
SetPerkActive(int: perkId) -> ?
```
Do not use: Does nothing towards the server

## ~~SetPerkOptions~~
```lua
SetPerkOptions(perkId, options) -> ?
```
Do not use: Does nothing towards the server
