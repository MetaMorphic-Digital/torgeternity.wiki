Each Item can be given one or more traits, some of which affect the item's use.

# List of Traits

The full list of traits can be found in your browser's console, by displaying the variable `CONFIG.torgeternity.allItemTraits`

For a specific item type, the list can be found in `CONFIG.torgeternity.specificItemTraits.<itemtype>`

The traits on the attacker/defender can be used to conditionally apply [[Active Effects]] to a skill check.

## Attacks

Each attack will have a set of **Attack Traits** (from the attacker's weapon/power) and a set of **Defense Traits** (from the defender's equipped armor).

*In the future, the attack and defense traits might be shown in the test's resulting chat card*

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
Any calculated shock is ignored (e.g. Relentless threats), including from Fatigue.

### ignoreWounds
Any calculated wounds is ignored (e.g. Taser weapon).

### dazing
If at least one wound is inflicted in an attack, one of the wounds is converted into 3 shock.

### {energy|fire|force|ice|lightning|psychic}Damage
Indicates that all the damage inflicted by this item is of the specified type (for use with Active Effects to modify an attack based on the type of damage).

### lowestArmor
Ignores any armour items on the target unless that armour has the `fullBody` trait.

### ignoresArmor
Any armour on the target is ignored when damage is inflicted.

## Melee traits

### nonLethal
If a Stormknight takes too many wounds, the prompt to make a Defeat test is skipped and the Stormknight is automatically set to Unconscious (KO).

### quick
The attack is marked as Favored if ALL the targets are Stymied or Very Stymied.

### twoHanded
When equipping this item, the item will only become equipped when marked as being in two hands.

### wounding
If a target takes any actual shock or wound damage, and the damage doesn't render the target unconscious or dead, then the target will have its Vulnerable state increased.

### Other traits _(no automation)_
small, thrown

## Ranged Weapon traits

### small/medium/large/veryLarge/hugeBlast
When an attack is made with a `Blast` trait, the number of targets is set to 1 regardless of how many tokens are actually targeted.

_(In the future, these could modify the list of available bursts in the Test Check dialog.)_

### short/long/heavyBurst _(no automation)_
In the future, these could modify the list of available bursts in the Test Check dialog.

### Others _(no automation)_
bulky, reload, blackPowder, shotgun, pistol, carbine

## Defense traits

### _(deprecated)_ {energy|fire|force|ice|lightning}Armor/Defense
When the `{type}Damage` attribute is on an Item used in a test, the defender will be checked for the corresponding `{type}Armor` and `{type}Defense` to modify the results of the test.

The value of Armor/Defense need to be set on the defending Actor by an AE, modifying the property `defenses.damageTraits.{type}Armor` or `defenses.damageTraits.{type}Defense`

_Since 13.27.0 these are deprecated and should be replaced by creating an AE with `Defend Against Trait` to the corresponding damage and the changes modify `system.defenses.armor` or `system.defenses.toughness` (with 'Apply Effect to Actor' ticked)._

### fullBody, torso
These two traits could affect the amount of cover shown in the Test Check dialog.

### supernaturalEvil, mindless
These traits can be be set on Items attached to threats to indicate that they are Supernatural Evil (AEs can then trigger based on this trait being present on the target by setting the AE's `Apply if Defend Trait` field to this trait).
- e.g. supernatural evil on the Undead perk, or mindless on the Mindless perk

## Other Traits
### attunable
Only a limited number of items with the `attunable` trait can be equipped at the same time (defined by `system.maxAttunable` on each actor, default to 1).
### artifact, holy, sacred
Only 1 item with each of these traits can be **carried** at a time.  (see `CONFIG.torgeternity.itemUniqueness` to change the limit).
### implement
Only 1 item with this trait can be **equipped** at a time.  (see `CONFIG.torgeternity.itemUniqueness` to change the limit).
### arcane
### enchanted
### consumable