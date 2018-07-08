Creates a group of buttons that display the tracked currencies.

Example:
```Lua
local Bags = LibContainer:New('bags', 'MyBags')
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local Currencies = Container:AddWidget('Currencies')
    Currencies:SetPoint('BOTTOMLEFT')
    Currencies:SetSize(1, 20)
end)
```
