This is the wiki for the LibContainer framework.

The framework is inteded to be distributed **ONLY** in an embedded fashion, and will complain when multiple instances of itself is present. See the [embedding page](Embedding) for guidance.

The framework is comprised of the following parts:
- [LibContainer](LibContainer) - The core of the framework
- [Parent](Parent) - Parent object for bags/bank
- [Bag](Bag) - Bags associated with a [Parent](Parent)
- [Slot](Slot) - Slots associated with a [Bag](Bag)
- [Category](Category) - Categories representing [Slots](Slot)
- [Container](Container) - Containers containing [Categories](Category)' [Slots](Slot)
- [Widget](Widget) - Widgets displayed on [Containers](Container)

In addition, there are a few utilities:
- [Callback](Callback) - Enabling callbacks in layouts
- [Event](Event) - Easy event handling
- [Item](Item) - Easy item data retrieval

The above parts and utilities are mixins, so there is a chain of dependencies between them.  
This separation makes it easier to maintain, and allows significant manipulation power in layouts.

There's also a host of bundled widgets:
- [Assign](Assign)
- [Auto Deposit](AutoDeposit)
- [Auto Vendor](AutoVendor)
- [Bags](Bags)
- [Currencies](Currencies)
- [Deposit](Deposit)
- [Free Slots](FreeSlots)
- [Money](Money)
- [Positioning](Positioning)
- [Restack](Restack)
- [Search](Search)

See [example layout implementations](Examples) for a quick tutorial to get started.