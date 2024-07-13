Here's an example of how you could use SynastriaCoreLib from your own addon.
Ideally, you should also embed this dependency so that players are not required to download it separately. If they happen to have a newer version installed separately, that version would automatically be used thanks to LibStub.

```lua
local CONST_ADDON_NAME = 'MyAddon'
MyAddon = LibStub('AceAddon-3.0'):NewAddon(CONST_ADDON_NAME)

local SynastriaCoreLib = LibStub('SynastriaCoreLib-1.0')
SynastriaCoreLib.RegisterCallback(MyAddon, SynastriaCoreLib.Events.ItemAttuned, 'OnItemAttuned')
SynastriaCoreLib.RegisterCallback(MyAddon, SynastriaCoreLib.Events.CustomGameData, 'OnCustomGameData')

function MyAddon:OnItemAttuned(itemId)
end

function MyAddon:OnCustomGameData(typeId, id, prev, cur)
end

local attuned = SynastriaCoreLib.IsAttuned(12345)

for _, perkInfo in ipairs(SynastriaCoreLib.Perks.GetActiveTasksText()) do
    print(perkInfo.perkId .. ': ' .. perkInfo.task)
end
```

## Embedding

You can embed SynastriaCoreLib in your own addon. Make sure you include all required libraries (from the `/Libs` folder), and then put the `SynastriaCoreLib-1.0` folder in there as well, as a library.
You are then able to include it in your `embed.xml` file:

```xml
<Include file="Libs\SynastriaCoreLib-1.0\SynastriaCoreLib-1.0.xml" />
```

Or `.toc` file
```
Libs\SynastriaCoreLib-1.0\SynastriaCoreLib.xml
```