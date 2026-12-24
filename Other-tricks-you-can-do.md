# Bestowing Items
Each Item has an "Inheritance" tab which identifies which other items will automatically be added to the Actor when this Item is added to an Actor.

This is used in the Race Items to grant race-specific items to the Actor automatically, without having to locate and add each Item individually.

# Modifying drag & drop skill macros
### __(available from v3.7.0 onwards)__
If you drag & drop a skill into the macro bar, you can have a quick access to this particular roll.


However, you can, if you want to, give the macro a standard Difficulty Number by adding a parameter to the macro. 

Normally, the one line in the macro will look like that:

```js
game.torgeternity.rollSkillMacro("survival", "mind", false);
```

This is how you'll find it if you open the macro editor window on your dragged out macro.

To add a difficulty, it needs another parameter. This can look like that:

```js
game.torgeternity.rollSkillMacro("survival", "mind", false, "hard");
```

From now on, if you click the macro, "Hard (14)" will be automatically assigned. 

You have the options of the following DNs (entered as case-sensitive strings):

- "veryEasy"
- "easy"
- "standard" (for standard, you don't have to add anything- standard is, well, standard)
- "challenging"
- "hard"
- "veryHard"
- "heroic"
- "nearImpossible"
- a specific number (added as the actual number, not a string).


# Configuring a default set of items to be added to a newly created Stormknight
Set `CONFIG.torgernity.SKdefaultItems` to an array of objects which define the uuid and optionally the quantity of each item to be added to a newly created Stormknight Actor.

For example, if `Item.pkBXF8U96DlGaB6u` is the UUID for a currency item, the following will add that item to the SK with the quantity set to 150.

`CONFIG.torgeternity.SKdefaultItems = [{ uuid : 'Item.pkBXF8U96DlGaB6u', quantity: 150 }]`