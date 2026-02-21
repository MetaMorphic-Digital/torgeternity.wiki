Torg Eternity uses Foundry's [Active Effects](https://foundryvtt.com/article/active-effects/) system to modify an Actor based on the owned Items. Active Effects can also be added directly to Actors.

Active Effects (AE) remain on the Item, so editing the AE from an Actor will actually be editing the AE on the Item owned by the Actor. (The list of AEs on the actor will specify from which Item it comes.)

The list of effects on an Actor identifies the source of the AE (either showing the name of the Item, or "none").

## Torg Specific Settings

The following settings will apply when the Item (e.g. weapon or spell) containing the AE is used in an attack.

- `Display as Combat Toggle` - this AE is displayed on the first tab of the Actor sheet to make it easy to toggle on/off.
- `Apply Effect on Attack` - on a successful check, this AE is transferred to the target using the `+Effect` button.
- `Apply Effect on Outcome` - when the check has a particular outcome (mishap, failure, standard, good, outstanding), this AE is transferred to the target using the `+Effect` button.
- `Apply If Attack Trait` - this AE will only be applied if the attacking token has one of these traits.
- `Apply if Defend Trait` - this AE will only be applied if the target has one of these defence traits (e.g. `supernaturalEvil`).

The AEs with `Apply Effect on Attack/Outcome` are only actually transferred to the target's via the "Effects" button displayed in the chat card.

## Special Attribute Keys

The following special attribute keys can be used in conjunction with the `Apply If Attack/Defend Trait` settings above:

- `test.damage` (number) will modify the damage inflicted by the Item with this AE.
- `test.weaponAP` (number) will modify the AP of the Item with this AE.
- `test.shock` (number) will modify the amount of shock inflicted (after the damage has been converted to wounds/shock).
- `test.wounds` (number) will modify the number of wounds inflicted (after the damage has been converted to wounds/shock).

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
