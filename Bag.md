### Bag:GetSlot(slotIndex)

Returns the Slot object by index.

* slotIndex - index of the slot (integer)


### Bag:UpdateSlots()

Updates all slots.


### Bag:UpdateCooldowns()

Updates the cooldown frame of all visible slots.


### Bag:UpdateSize()

Updates the amount of slots the bag contains.


### Bag:CreateSlot(slotIndex)

Creates and returns a Slot with the given index.  
The Slot object is templated based on the Bag identifier, and is assigned a location from the
ItemLocation ObjectAPI, and mixed in with the Item mixin. It is also assigned with predictable keys
that represents its child frames, textures and fontstrings.

* slotIndex - slot index (integer)
