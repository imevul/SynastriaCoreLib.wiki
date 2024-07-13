# Types

## CustomGameDataType
| Name              | Value |
|-------------------|-------|
| PERK_ACQUIRED     | 1     |
| PERK_LIMIT        | 2     |
| PERK_ACTIVE       | 3     |
| PERK_PROG         | 4     |
| PERK_TASKASSIGN1  | 6     |
| PERK_TASKASSIGN2  | 7     |
| PERK_TASKPARTY    | 9     |
| PERK_OPTIONS      | 10    |
| ATTUNE_HAS        | 11    |
| MYTHIC_SELECT     | 12    |
| RESOURCE_BANK     | 13    |
| RESOURCE_LAST     | 14    |
| ATTUNE_RANDOMPROP | 15    |

# Consts
| Name              | Value                            |
|-------------------|----------------------------------|
| MAX_ITEMID        | (current max itemId in the game) |

# Functions
## GetCustomGameDataCount
```lua
GetCustomGameDataCount(int: typeId) -> int
```

## GetCustomGameDataIndex
```lua
GetCustomGameDataIndex(int: typeId, int: index) -> int|string
```

## GetCustomGameData
```lua
GetCustomGameData(int: typeId, int: index) -> int|float
```

## GetItemInfoCustom
```lua
GetItemInfoCustom(int: itemId) -> ...|nil
```

## GetItemExtraCustom
```lua
GetItemExtraCustom(int: itemId) -> nil|?
```

## CustomGetRaceId
```lua
CustomGetRaceId() -> int
```

## CustomGetClassId
```lua
CustomGetClassId() -> int
```

## CustomIsClassMask
```lua
CustomIsClassMask(int: mask) -> bool
```

## GetItemTagsCustom
```lua
GetItemTagsCustom(int: itemId) -> int, ...
```

Example use:
```lua
local itemTags1, itemTags2 = GetItemTagsCustom(itemId)
local isMythicItem = bit.band(itemTags1 or 0, 0x80) ~= 0
local hasRandomAffix = bit.band(itemTags2 or 0, 1) ~= 0
local randomAffixCanRollResist = bit.band(itemTags2 or 0, 2) ~= 0
local itemHasBaseResistWhenAttuned = bit.band(itemTags2 or 0, 4) ~= 0
```

## OpenAttuneSummary
```lua
OpenAttuneSummary() -> nil
```
Opens the attunement window. Note that the stats are not refreshed when the window is opened this way! To refresh the attunement stats, you have to use the spell

## OpenPerkMgr
```lua
OpenPerkMgr() -> nil
```
Opens the Perk manager window

## OpenResourceSummary
```lua
OpenResourceSummary() -> nil
```
Opens the Resource Bank window
