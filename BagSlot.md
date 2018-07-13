This widget adds additional slots to the [Parent](Parent) that represents the bags the item
[Slots](Slot) are placed in.

The layout is responsible for positioning (and optionally styling) the bag slots.  
See the [Bags](Bags) widget for a way to toggle the visibility of the bag slots.

In addition, this widget has a few methods on the slots themselves, but does not have the
[Slot](Slot) or [Item](Item) methods.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:AddBagSlots()
```

- Callbacks:
   - On [Slot](Slot)
      - `PreUpdate(Slot)` - Fired before a slot is updated.
      - `PostUpdate(Slot)` - Fired after a slot is updated.
   - On [Parent](Parent)
      - `PostCreateBagSlot(Slot)` - Fired after a bag slot is created.

***

### BagSlot:GetInventoryID()

Returns the intentory ID for the [BagSlot](BagSlot).  
Alias for `ContainerIDToInventoryID(BagSlot:GetID())`.

***

### BagSlot:GetSlotTexture()

Returns the texture ID for the [BagSlot](BagSlot).  
Alias for `GetInventoryItemTexture('player', BagSlot:GetInventoryID())`.

***

### BagSlot:IsSlotLocked()

Returns true/false if the [BagSlot](BagSlot) is locked or not.  
Alias for `IsInventoryItemLocked(BagSlot:GetInventoryID())`.

***

### BagSlot:IsBankSlot()

Returns true/false if the [BagSlot](BagSlot) belongs to the bank or not.

***

### BagSlot:IsSlotPurchased()

Returns true/false if the [BagSlot](BagSLot) is purchased or not.

Always returns true for non-bank bag slots.

***

### BagSlot:HasBag()

Returns true/false if the [BagSlot](BagSlot) has a bag or not (is empty).

***

### BagSlot:GetID()

Returns the bag slot's bag index.
