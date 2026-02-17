Torg Eternity uses Foundry's [Active Effects](https://foundryvtt.com/article/active-effects/) system to modify an Actor based on the owned Items.

_Despite other wiki pages, it IS possible to edit active effects on embedded Items on an Actor. Updates to the AE will apply immediately._

Active Effects remain on the Item, so editing the AE from an Actor will actually be editing the AE on the Item owned by the Actor. (The list of AEs on the actor will specify from which Item it comes.)

## Torg Specific Settings

The following settings will apply when the Item (e.g. weapon or spell) containing the AE is used in an attack.

- `Apply Effect on Attack` - this AE is transferred to the Target on a successful attack.
- `Apply Effect on Outcome` - this AE will only be considered if the skill check/attack has a particular Outcome (mishap, failure, standard, good, outstanding).
- `Apply If Attack Trait` - this AE will only be applied if the attacking token has one of these traits.
- `Apply if Defend Trait` - this AE will only be applied if the target has one of these defence traits (e.g. supernaturalEvil).

## Special Attribute Keys

The following two special attribute keys can be used in conjunction with the Apply If Attack/Defend Trait(s) above:

- `test.damage` (number) will modify the damage inflicted by the Item with this AE.
- `test.weaponAP` (number) will modify the AP of the Item with this AE.

## Examples

`Slayer's Gun` could have an AE called "Holy Water Shells" with:
- `Display as Combat Toggle` ticked (so the ammo can be selected on the main page of the Actor sheet)
- `Apply Effect on Attack` ticked
- `Apply if Defend Trait` set to `Supernatural Evil`
- `test.damage` set to `2`

`Holy Water (Flask)` should have basic flat damage of "0" and have an AE with:
- `Apply Effect on Attack` ticked
- `Apply if Defend Trait` set to `Supernatural Evil`
- `test.damage` set to `12`
