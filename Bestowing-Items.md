_(System version 13.30+)_

Any type of Item (not just race) can bestow a set of child Items to an Actor.

Items have a tab called "Inheritance". At any time before an Item is added to an Actor, you can drag and drop additional items into the "Inheritance" tab.

When the bestowing Item is dropped onto an Actor, the bestowed items are automatically added to the same Actor.

When the bestowing Item is deleted from the Actor, all items bestowed by that Item are removed from the Actor.

The bestowed items can't be manually deleted from the Actor.

Once a bestowing Item has been dropped onto an Actor, the list of bestowed items can not be changed on the Item. You will have to delete the version currently on the Actor and replace it with a modified version.

If a bestowed item bestows other items, then those will also be added (and so on).

Bestowed item details are copied when the item is dragged onto the parent (bestowing) Item. Thus if you make changes to the child Item you will need to replace the copy on the bestowing item.

There is a specific restriction for **Race** Items that the only type of Perks it will accept are racial perks (other types of Item are allowed without restriction).

(Note: bestowed items are stored on the actual bestowing item, so there's no possibility of creating infinite loops.)

### Refresh

The Refresh button in the Inheritance tab of the Item will replace the existing stored Items with the latest version from each original Item. (A reference is stored inside the inheritance to remember the original source item.)

### Active Effects

An item can be added to an Active Effect (using the "Item to Bestow" field) so that when the Active Effect is transferred to the target that Item (and any items it bestows) are also bestowed onto the Actor.

Only one item can be directly attached to an Active Effect (but that Item could bestow other items as usual).

Deleting the active effect from the Actor will delete the item(s) bestowed by that AE.

For instance, if the AE was transferred by use of a power that requires concentration, on removing the concentration from the caster the Active Effect along with the item it bestowed are removed from the targets.