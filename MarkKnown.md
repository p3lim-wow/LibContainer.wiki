Creates a button that allows re-categorizing the entire New [category](Category)'s [slots](Slot),
marking them as "known" items.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local MarkKnown = Container:AddWidget('MarkKnown')
    MarkKnown:SetPoint('TOPRIGHT')
    MarkKnown:SetSize(20, 20)
    MarkKnown:SetTexture(...)
end)
```
