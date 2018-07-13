The Slot mixin is the bread and butter of LibContainer, it's the mixin that essentially becomes
the Slot objects that the users see whenever they open their bags.

Performance and efficiency is a high priority for this mixin, and as such, most of the data is
cached in some form, and updates are only done in batches to prevent unnecessary updates.

Slots are parented to a [Bag](Bag), and are anchored to [Containers](Container).

- Callbacks:
   - On [Slot](Slot):
      - `PreUpdateVisibility(Slot)` - Fired before a slot has its visibility altered.
      - `PostUpdateVisibility(Slot)` - Fired after a slot has its visibility altered.
      - `PreUpdate(Slot)` - Fired before a slot is updated.
      - `PostUpdate(Slot)` - Fired after a slot is updated.
      - `PreUpdateCooldown(Slot)` - Fired before a slot has its cooldown update.
      - `PostUpdateCooldown(Slot)` - Fired after a slot has its cooldown update.
   - On [Parent](Parent):
      - `PostCreateSlot(Slot)` - Fired after a slot is created.

***

### Slot:UpdateVisibility()

Updates the visibility and hides/shows and updates the Slot.  
If the Slot is updated, its Category will be updated as well.

***

### Slot:Update()

Updates a Slot.  
This is intended for updating its children's parameters.

***

### Slot:UpdateLock()

Updates the locked status of the Slot.

***

### Slot:SetCategory(categoryIndex)

Adds the Slot to the given Container.

* categoryIndex - category index the Slot should be attached to a Container for (integer)

***

### Slot:GetCategory()

Returns the category index the Slot is attached to a Container for.

***

### Slot:UpdateCategory()

Updates the Slot category with the best suited one (see [Slot:GuessCategory()][Slot#slotguesscategory]).

***

### Slot:RemoveCategory()

Removes the Slot from the current Container it is attached to.

***

### Slot:AssignCategory(categoryIndex)

Assigns a persistent category to the Slot's item by index.

* categoryIndex - the index of the category to assign the item in the slot to (integer)

***

### Slot:ClearCategory()

Clears any persistent category assigned to the Slot's item.

***

### Slot:GuessCategory([...])

Iterates through the available [Categories](Category) and returns the best suited one for the Slot.  
Any categories disabled on the Parent will not be traversed.

* ... - category name(s) to ignore (string(s), optional)

***

### Slot:UpdateCooldown()

Updates the cooldown for the Slot.

***

### Slot:GetID()

Returns the [Slot](Slot)'s index.

***

### Slot:OverrideSearch(isMatched)

This is an overridable function that will replace the default search widget
filtering method, see [Search](Search).

The `isMatched` parameter is a boolean flag if the Slot should be filtered
or not.
