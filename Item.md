### Item:ContinueOnItemLoad(callback)

Executes the callback once the item has been loaded on the client (see FrameXML/ObjectAPI/Item.lua).

* callback - callback function (function)


### Item:ClearCache()

Clears all variable item information.


### Item:Clear()

Clears all cached item information.


### Item:CacheItemInfoInstant()

Caches intantly available item information.


### Item:CacheItemQuestInfo()

Caches quest-related item information.


### Item:GetItemSubClass()

Returns the non-empty Item's sub-class identifier.


### Item:GetItemClass()

Returns the non-empty Item's class identifier.


### Item:IsNewItem()

Returns true/false if the non-empty Item is a "new" item or not.


### Item:IsBattlePayItem()

Returns true/false if the non-empty Item is a "Battle Pay" item or not.


### Item:IsItemQuestActive()

Returns true/false if the non-empty Item's quest is active or not.


### Item:IsItemQuestItem()

Returns true/false if the non-empty Item is a quest item or not.


### Item:GetItemQuestID()

Returns the non-empty Item's quest identifier, if any.


### Item:IsItemValuable()

Returns true/false if the non-empty Item is valuable or not.


### Item:GetItemValue()

Returns the merchant sell value of the non-empty Item.


### Item:IsItemLocked()

Returns true/false if the the non-empty Item is locked or not.


### Item:GetItemCount()

Returns the number of items in the non-empty Item's location.


### Item:GetItemTexture()

Returns the non-empty Item's texture path.


### Item:GetItemLevel()

Returns the non-empty Item's level.


### Item:GetItemQualityColor()

Returns a Color object for the non-empty Item.


### Item:GetItemQuality()

Returns the non-empty Item's quality integer.


### Item:GetItemLink()

Returns the non-empty Item's hyperlink.


### Item:GetItemID()

Returns the non-empty Item's identifier.


### Item:GetItemCooldown()

Returns the start, duration and enabled flag for the non-empty Item's cooldown status, if any.


### Item:IsItemEmpty()

Returns true/false if the Item is empty or not.


### Item:GetBagAndSlot()

Returns the Bag identifier and the Slot index for the Item.


### Item:GetItemLocation()

Returns the ItemLocation object (see FrameXML/ObjectAPI/ItemLocation.lua)


### Item:SetItemLocation(itemLocation)

Sets the ItemLocation for the Item (see FrameXML/ObjectAPI/ItemLocation.lua)

* itemLocation - ItemLocation object (object)


The Item mixin is based off Blizzard's ItemMixin (see FrameXML/ObjectAPI/Item.lua), and serves the
purpose of easy access to item data.

The data is cached as much as possible to increase performance and reduce load times.

All of the methods of this mixin is inherited by the [Slot](Slot) objects.
