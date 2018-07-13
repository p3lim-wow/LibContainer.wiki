The Bag mixin is a mostly transparent object. It serves as the parent for [Slots](Slot), and as
a "proxy" between the [Parent](Parent) and the [Slot](Slot) for events and updates.

The main reason for its existance is to allow 3rd-party addons to easily attach to the [Slots](Slot)
in each container and get predictable information through Slot parent identifiers.

***

### Bag:GetSlot(slotIndex)

Returns the Slot object by index.

* slotIndex - index of the slot (integer)

***

### Bag:GetSlots()

Returns a table of all Slot objects for the Bag.

***

### Bag:UpdateSlots()

Updates all slots.

***

### Bag:UpdateCooldowns()

Updates the cooldown frame of all visible slots.

***

### Bag:GetID()

Returns the [Bag](Bag)'s ID.

***

### Bag:CreateSlot(slotIndex)

Creates and returns a Slot with the given index.  
The Slot object is templated based on the Bag identifier, and is assigned a location from the
ItemLocation ObjectAPI, and mixed in with the Item mixin. It is also assigned with predictable keys
that represents its child frames, textures and fontstrings.

* slotIndex - slot index (integer)
