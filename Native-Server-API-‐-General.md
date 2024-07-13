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
## GetCustomGameDataCount(typeId) -> int
## GetCustomGameDataIndex(typeId, index) -> int|string
## GetCustomGameData(typeId, index) -> int|float
## GetItemInfoCustom(itemId) -> ...|nil
## GetItemExtraCustom(itemId) -> nil|
## CustomGetRaceId() -> int
## CustomGetClassId() -> int
## CustomIsClassMask(mask) -> bool
## GetItemTagsCustom(itemId) -> int, ...

## OpenAttuneSummary()
Opens the attunement window. Note that the stats are not refreshed when the window is opened this way! To refresh the attunement stats, you have to use the spell

## OpenPerkMgr()
Opens the Perk manager window

## OpenResourceSummary()
Opens the Resource Bank window
