Creates an editbox that will match the input against items in all [Parents](Parent)' [Bag](Bag) [Slots](Slot).  
This widget should only be created on one Parent, not all, and preverably on the Inventory [Container](Container)
as it's a persistent Container.

Valid data matching against:
- item ID
- item name
- item quality name (localized), e.g. "epic" for purple items
- item inventory type name (localized), e.g. "finger" for rings

It will match parts of names, which can be specified with multiple words.  
E.g. "fr bag" will match for "Frostweave Bag".

[Slots](Slot) not matched with the text will (by default) be dimmed by 90%, this behavior can be
altered with [Slot:OverrideSearch()](Slot#slotoverridesearchismatched).

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local Search = Container:AddWidget('Search')
    Search:SetPoint('BOTTOM')
    Search:SetSize(200, 20)
end)
```
