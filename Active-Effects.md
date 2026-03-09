Torg Eternity uses Foundry's [Active Effects](https://foundryvtt.com/article/active-effects/) system to modify an Actor based on the owned Items. Active Effects can also be added directly to Actors.

Active Effects (AE) remain on the Item, so editing the AE from an Actor will actually be editing the AE on the Item owned by the Actor.

The list of effects on an Actor identifies the source of the AE (either showing the name of the Item, or "none").

## Torg Specific Settings

The following settings will apply when the Actor or Item (e.g. weapon or spell, or ammo on a weapon) containing the AE is used in an attack.

### Display as Combat Toggle
This AE is displayed on the first tab of the Actor sheet to make it easy to toggle on/off.

### Transfer on Success (Only prior to 13.27.0)
On a successful test, this AE can be transferred to the target using the `+Effect` button. (Do NOT set this if you are setting "Transfer on Outcome" on this AE.

### Transfer on Outcome
When the test has a particular outcome (mishap, failure, standard, good, outstanding, any success, any failure), this AE can be transferred to the target using the `+Effect` button - the AE will then be active directly on the target Actor.

### Transfer To
By default this will be "Target", but it can be set to "Actor" to enable the effects to be set on the Actor initiating the test.

### Apply If Attack Trait
This AE will only be applied if the Item being used for the attack has one of these traits, or the ammo if a weapon with ammo is being used for the test. (If this AE is marked to be transferred, then this setting is transferred to the target rather than being applied to the original test).

### Apply if Defend Trait
This AE will only be applied if the target has one of these defence traits (e.g. `supernaturalEvil`) on equipped armour, a perk, special ability, or rollable special ability (see `CONFIG.torgeternity.defenseTraits` for the full list of traits which are considered to be defense traits).  (If this AE is marked to be transferred, then this setting is transferred to the target rather than being applied to the original test).

### Defend Against Trait
This AE will be applied to a test being made by ANOTHER actor which is targeting THIS actor, if the targeting actor (the attacker) has an attack trait or a defense trait which matches one of the traits provided in this field. (This is how to get 'Ward Enemy' to work.)

### +Transfer button
In a test result involving an Item with an AE that has one of the two Transfer options set, then the AEs are only actually transferred to the target's via the "Effects" button displayed in the chat card.

## Special Attribute Keys

The following special attribute keys can be used to affect any attack test (and are particularly useful in conjunction with the Apply if Defend Trait to target specific creature types):

- `test.damage` (number) will modify the damage inflicted by the Item with this AE.
- `test.weaponAP` (number) will modify the AP of the Item with this AE.
- `test.shock` (number) will modify the amount of shock inflicted (after the damage has been converted to wounds/shock).
- `test.wounds` (number) will modify the number of wounds inflicted (after the damage has been converted to wounds/shock).

## Examples

`Slayer's Gun` could have an AE called "Holy Water Shells" with:
- `Display as Combat Toggle` ticked (so the ammo can be selected on the main page of the Actor sheet)
- `Apply if Defend Trait` set to `Supernatural Evil`
- `test.damage` set to `2`

`Holy Water (Flask)` should have basic flat damage of "0" and have an AE with:
- `Apply if Defend Trait` set to `Supernatural Evil`
- `test.damage` set to `12`

`Ward Enemy` spell effects:
- `Transfer on Outcome` set to `Standard Success`
- `Transfer To` set to `Target`
- `Defend Against Trait` set to `Supernatural Evil`
- The Changes tab should list the 7 defensive traits with change mode Add and Value 1.
- _See the spell on the Renegade Priest archetype shipped with the game system._
