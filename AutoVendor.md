Creates a button that allows toggling whether junk should be auto-sold to merchants.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local AutoVendor = Container:AddWidget('AutoVendor')
    AutoVendor:SetPoint('TOPRIGHT')
    AutoVendor:SetSize(20, 20)
    AutoVendor:SetTexture(...)
end)
```
