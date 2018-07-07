This widget adds a "fake" [Slot](Slot) to the bags' or bank's Inventory [Category](Category).
This Slot serves two purposes:
1. Displaying the number of free slots left in the player's inventory as the item count text
2. Putting items into this slot will place them in the first free inventory slot available

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:AddFreeSlot()
```
