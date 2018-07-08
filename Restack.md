Creates a button that allows the user to sort the bags, bank or reagent bank.  
Since LibContainer is a category-based bag framework, sorting functionality doesn't make much sense,
but it's useful for re-stacking items to save space, hence the name.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local Restack = Container:AddWidget('Restack')
    Restack:SetPoint('TOPRIGHT')
    Restack:SetSize(20, 20)
    Restack:SetTexture(...)
end)
```
