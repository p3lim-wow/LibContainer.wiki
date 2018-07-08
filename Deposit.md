Creates a button that when clicked deposits all reagents from the inventory to the reagent bank.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local Deposit = Container:AddWidget('Deposit')
    Deposit:SetPoint('TOPRIGHT')
    Deposit:SetSize(20, 20)
    Deposit:SetTexture(...)
end)
```
