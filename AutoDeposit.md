Creates a button that allows toggling whether reagents should be auto-deposited to the reagent bank.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local AutoDeposit = Container:AddWidget('AutoDeposit')
    AutoDeposit:SetPoint('TOPRIGHT')
    AutoDeposit:SetSize(20, 20)
    AutoDeposit:SetTexture(...)
end)
```
