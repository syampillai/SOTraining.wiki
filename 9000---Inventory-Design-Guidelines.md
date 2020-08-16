A class representing **Part Numbers** must be extended from the class `core.storedobject.core.InventoryItemType` and a class representing an **Item** in the inventory must be extended from the class `core.storedobject.core.InventoryItem`. The class names should be selected in such a way that the name of the part number class can be obtained by adding the word "Type" to the class name of the item class.  

Example:  
`com.mycompany.neem.inventory.AviationComponentType` Part numbers of aviation components  
`com.mycompany.neem.inventory.AviationComponent` Items (aviation components) in the inventory  

For a simple inventory system, the platform classes (`core.storedobject.core.InventoryItemType` and `core.storedobject.core.InventoryItem`) may be used directly instead of creating derived classes.

Stores are represented by `core.storedobject.core.InventoryStore` class. This class may be extended if required.

Items are always located at a place called "inventory location" (represented by the base class `core.storedobject.core.InventoryLocation`) and this is an attribute of the `core.storedobject.core.InventoryItem` class. However, `core.storedobject.core.InventoryLocation` is an abstract class and it has 3 concrete sub-classes viz. `core.storedobject.core.InventoryBin`, `core.storedobject.core.InventoryVirtualLocation` and `core.storedobject.core.InventoryFitmentLocation`.

`core.storedobject.core.InventoryBin`  
This class represents the actual bin locations in a store. It has a *hierarchy* concept - a bin can have a parent bin 
 