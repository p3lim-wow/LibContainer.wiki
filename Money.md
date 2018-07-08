Creates a button that displays the amount of money the player has.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local Money = Container:AddWidget('Money')
    Money:SetPoint('TOPRIGHT')
end)
```
