Each Item can be given one or more traits, some of which affect the item's use.

# List of Traits

The full list of traits can be found in your browser's console, by displaying the variable `CONFIG.torgeternity.allItemTraits`

For a specific item type, the list can be found in `CONFIG.torgeternity.specificItemTraits.<itemtype>`

## Attacks

Each attack will have a set of **Attack Traits** (from the attacker's weapon/power) and a set of **Defense Traits** (from the defender's equipped armor).

*In the future, the attack and defense traits might be shown in the test's resulting chat card*

# Automated Traits

### fragile
When an attack roll is a natural 1, an additional reminder message is added to the chat card.

### painful
When an attack inflicts shock, 1 additional shock is added to the total calculated shock.

### stagger
When an attack inflicts shock, an additional message and a **Stymied** button are added to the chat card. (The stymied button will affect the target.)

### trademark
When a bonus die is rolled, the trademark rule is applied.

### unwieldy
On a miss, an additional message and a **Vulnerable** button are added to the chat card. (The vulnerable button will affect the attacker.)

### ignoreShock
Any calculated shock is ignored (e.g. Relentless threats).

### ignoreWounds
Any calculated wounds is ignored (e.g. Taser weapon).

### dazing
If at least one wound is inflicted in an attack, one of the wounds is converted into 3 shock.

# Future Possible Automation

## Melee traits

### Other traits
nonLethal, small, quick, wounding, thrown, twoHanded

## Ranged Weapon traits

### short/long/heavyBurst
These could modify the list of available bursts in the Test Check dialog.

### small/medium/large/veryLarge/hugeBlast
These could modify the list of available blasts in the Test Check dialog.

### energyDamage, fireDamage, forceDamage, iceDamage, lightningDamage
These traits could be used to identify which of the defense Armor/Defense traits would apply to the attack.

### Others
bulky, reload, blackPowder, shotgun, pistol, carbine

lowestArmor, ignoresArmor

## Defense traits

### fullBody, torso
These two traits could affect the amount of cover shown in the Test Check dialog.

### energyArmor, fireArmor, forceArmor, iceArmor, lightningArmor
When attack damage is of the appropriate type then this trait will add to the Armor rating of the defender.

### energyDefense, fireDefense, forceDefense, iceDefense, lightningDefense
When the attack damage is of the appropriate type then this trait will add to the Defense rating of the defender.

### supernaturalEvil
This trait can be be set on Items (e.g. Undead Perk) attached to threats to indicate that they are Supernatural Evil (AEs can then trigger based on this trait being present on the target by setting the AE's `Apply if Defend Trait` field to this trait).