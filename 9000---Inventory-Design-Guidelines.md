A class representing **Part Numbers** must be extended from the class `core.storedobject.core.InventoryItemType` and a class representing an **Item** in the inventory must be extended from the class `core.storedobject.core.InventoryItem`. The class names should be selected in such a way that the name of the part number class can be obtained by adding the word "Type" to the class name of the item class.  

Example:  
`com.mycompany.neem.inventory.AviationComponentType` Part numbers of aviation components  
`com.mycompany.neem.inventory.AviationComponent` Items (aviation components) in the inventory  

For a simple inventory system, the platform classes (`core.storedobject.core.InventoryItemType` and `core.storedobject.core.InventoryItem`) may be used directly instead of creating derived classes.

Stores are represented by `core.storedobject.core.InventoryStore` class. This class may be extended if required.

Items are always located at a place called "inventory location" (represented by the base class `core.storedobject.core.InventoryLocation`) and this is an attribute of the `core.storedobject.core.InventoryItem` class. However, `core.storedobject.core.InventoryLocation` is an abstract class and it has 3 concrete sub-classes viz. `core.storedobject.core.InventoryBin`, `core.storedobject.core.InventoryVirtualLocation` and `core.storedobject.core.InventoryFitmentPosition`.

#### `core.storedobject.core.InventoryBin`  
This class represents the actual bin locations in a store. It has a *hierarchy* concept - a bin can have a parent bin and items can be binned at any hierarchy. For example, an inventory store may be in a building with multiple "rooms", each room may have multiple "shelves" and each shelf can have multiple "racks" etc. Big items may be just stored in a "room" but small items such as "nuts" etc. may be stored in a specific bin of a rack. So, in the system, an instance of `core.storedobject.core.InventoryBin` can be anything like a "room", a "shelf", a "rack" or even the "floor" of a room. In fact, the whole store can be considered as a "large bin" and such a bin (an instance of `core.storedobject.core.InventoryStoreBin` that is a final class extended from `core.storedobject.core.InventoryBin`) is automatically created when the store is created.

#### `core.storedobject.core.InventoryVirtualLocation`  
This is a final class and it represents locations that are not really "bins" in a store. An item may be located at various other places other than in the store. For example, when we send an item to a "repair organization" for repair, the item is located at the repair organization's premises. Similarly, when a new item is purchased, we can say that the item was located at a supplier's place and when we purchase it, it got moved from the vendor location to a bin location in the store.

#### `core.storedobject.core.InventoryFitmentPosition`
This too is a final class and it represents an "assembly location". An item may be an "assembly" (assemblies can be defined in the class `core.storedobject.core.InventoryAssembly`) and each item fitted on to an assembly has a location and that location is represented by this class. Instances of this class are automatically created and maintained by the platform and are determined by the definition of the assembly.
