Creates a button that will toggle the visibility of [bag slots](BagSlot) when clicked.  
It's completely useless unless also implementing the [BagSlot](BagSlot) widget in the layout.

Example:
```lua
Bags:SetPoint('CENTER')
Bags:On('PostCreateContainer', function(Container)
    local Bags = Container:AddWidget('Bags')
    Bags:SetPoint('TOPRIGHT')
    Bags:SetSize(20, 20)
    Bags:SetTexture(...)
end)
```
