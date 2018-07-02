### Slot:UpdateVisibility()

Updates the visibility and hides/shows and updates the Slot.  
If the Slot is updated, its Category will be updated as well.


### Slot:Update()

Updates a Slot.  
This is intended for updating its children's parameters.


### Slot:UpdateLock()

Updates the locked status of the Slot.


### Slot:SetCategory(categoryIndex)

Adds the Slot to the given Container.

* categoryIndex - category index the Slot should be attached to a Container for (integer)


### Slot:GetCategory()

Returns the category index the Slot is attached to a Container for.


### Slot:UpdateCategory()

Iterates through the available Categories, removes the Slot from the previous Container and adds it
to the new one.  
Any categories disabled on the Parent will not be traversed.


### Slot:RemoveCategory()

Removes the Slot from the current Container it is attached to.


### Slot:UpdateCooldown()

Updates the cooldown for the Slot.
