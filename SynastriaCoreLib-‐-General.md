These are general functions to make your life as an addon developer easier.

## parseItemIdAndLink
```lua
SynastriaCoreLib.parseItemIdAndLink(int|string: itemIdOrLink, nil|int: suffixId) -> nil|int: itemId, nil|string: itemLink
```
Will try to parse whatever you sent (be it an itemId or a weirdly formatted itemLink) and will do its best to return both an itemId and an itemLink to you.
The optional suffixId is only used when the first parameter is an itemId.

## parseItemId
```lua
SynastriaCoreLib.parseItemId(string: itemLink, nil|int: default) -> nil|int
```
Will try to parse the itemId from an itemLink and return it. If not successful it will return the default you provided (or nil).

## parseSuffixId
```lua
SynastriaCoreLib.parseSuffixId(string: itemLink, nil|int: default) -> nil|int
```
Will try to parse the item suffix from an itemLink and return it. If not successful it will return the default you provided (or nil).

## isValidItemId
```lua
SynastriaCoreLib.isValidItemId(itemId) -> bool
```
Basic check if the itemId is valid. (Might be made smarter in the future.)

## getValidItemId
```lua
SynastriaCoreLib.getValidItemId(int: itemId, nil|int: default) -> nil|int
```
Will return the itemId if it's valid, otherwise it will return whatever default you provided (or nil).

## GetRace
```lua
SynastriaCoreLib.GetRace() -> int: raceId
```
Will return the current player's race.

## GetClass
```lua
SynastriaCoreLib.GetClass() -> int: raceId
```
Will return the current player's class.

## PlayerIsClassMask
```lua
SynastriaCoreLib.PlayerIsClassMask(int: classMask) -> bool
```
Checks if the player is one of the classes specified in the classMask.

## PlayerIsRaceMask
```lua
SynastriaCoreLib.PlayerIsRaceMask(int: raceMask) -> bool
```
Checks if the player is one of the races specified in the raceMask.

## AllCustomGameData
```lua
SynastriaCoreLib.AllCustomGameData(CustomDataTypes: typeId, nil|function: filterFnc) -> Iterator
```
Returns an iterator for the specified CustomData for use in `for .. in`, optionally filtered.
See [CustomDataTypes](https://github.com/imevul/SynastriaCoreLib/wiki/SynastriaCoreLib-%E2%80%90-Types#customdatatypes) for which types are available.

## LoadItem
```lua
SynastriaCoreLib.LoadItem(int|string: itemIdOrLink, nil|function: fnc) -> bool
```
Will try to load the item from the server (similar to how AtlasLoot does).
The optional callback function you can provide is called when the loading has finished using the following parameters, and ignores any return value:
```lua
fnc(string: itemName, string: itemLink)
```
