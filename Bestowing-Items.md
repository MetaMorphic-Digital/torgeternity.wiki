_(Torg Eternity 13.30.0 onwards)_

Any type of Item (not just race) can bestow a set of child Items to an Actor.

Items have a tab called "Inheritance". At any time before an Item is added to an Actor, you can drag and drop additional items into the "Inheritance" tab.

- When the bestowing Item is dropped onto an Actor, the bestowed items are automatically added to the same Actor.
- When the bestowing Item is deleted from the Actor, all items bestowed by that Item are removed from the Actor.
- The bestowed items can't be manually deleted from the Actor.
- If a bestowed item bestows other items, then those will also be added (and so on).
0 Bestowed item details are copied when the item is dragged onto the parent (bestowing) Item. Thus if you make changes to the child Item you will need to replace the copy on the bestowing item.
- (Note: bestowed items are stored on the actual bestowing item, so there's no possibility of creating infinite loops.)
- An item can be added to an Active Effect so that when the Active Effect is transferred to the target that Item (and any items it bestows) are also bestowed onto the Actor.
  - Only one item can be directly attached to an Active Effect (but that Item could bestow other items as usual).
  - Deleting the active effect will delete the item(s) bestowed by that AE.
  - Therefore, if the AE was transferred by use of a power that requires concentration, on removing the concentration from the caster, the Active Effect along with the item it bestowed are removed from the targets.

### Active Effects

The field "Item to Bestow" on the Torg tab of an Active Effect can be used to specify a single item will be added to the target actor when the active effect is transferred to that actor. Just like other above, the item being bestowed by the active effect can have its own set of items which will be imbued at the same time.