### LibContainer:DisableBlizzard(parentType)

Disables the stock UI for the given parent type (see [Parent:GetType()](Parent#parentgettype)).

* parentType - parent container type (string)

***

### LibContainer:SetDatabase(globalName)

Set the global name for the database.

* globalName - global savedvariable name (string)

***

### LibContainer:ResetDatabase()

Resets the database back to the defaults.

***

### LibContainer:SetVariable(key, value)

Sets the variable value by key.

* key   - savedvariable key (string)
* value - savedvariable value (string|number|boolean)

***

### LibContainer:GetVariable(key)

Returns the variable value by key.

***

### LibContainer:AddCategory(index, name[, localizedName], filterFunc[, sortFunc])

Adds a category for the slots to be sorted and displayed within.

* index         - default priority for the category (integer)
* name          - name of the category (string)
* localizedName - localized name of the category (string, optional, default = name)
* filterFunc    - function that will determine how an item should be flagged as part of this category (function)
* sortFunc      - function that will determine how the items in the category should be sorted (function, optional)

***

### LibContainer:GetCategories()

Returns a table of all categories.  
The table is indexed by the category index and valued with the Category data table.

***

### LibContainer:GetCategory(index)

Returns a table of the category, mixed in with the Category mixin.

* index - default priority for the category (index)

***

### LibContainer:GetCategoryByName(name)

Returns a table of the category, mixed in with the Category mixin.

* name - name of the category (string)

***

### LibContainer:GetCategoryIndexByName(name)

Returns the category index for a category by name.

* name - name of the category (string)

***

### LibContainer:New(parentType[, name][, parent])

Creates and returns a new Parent.

* parentType - type of Parent to represent (string, 'bags'|'bank')
* name          - name of the Parent (string, optional, default = parent AddOn name + parentType)
* parent        - parent for the Parent frame (frame|string, optional, default = UIParent)

***

### LibContainer:RegisterWidget(name, enableFunc[, disableFunc][, updateFunc][, createFunc])

Registers a new widget with the given name.

* name        - name of the new widget (string)
* enableFunc  - function which is run when the widget is created (function)
* disableFunc - function which is run when the widget is disabled (function, optional)
* updateFunc  - function which is run on event updates (function, optional)
* createFunc  - function which creates and returns the widget (function, optional)
