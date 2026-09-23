The following stats are modifiable through the [[Active Effects]] tabs for items and actors:

## Attributes
* system.attributes.charisma.value
* system.attributes.dexterity.value
* system.attributes.mind.value
* system.attributes.spirit.value
* system.attributes.strength.value

### Other fields on attributes
* system.attributes.`attributeName`.damageMod
* system.attributes.`attributeName`.isFav
* system.attributes.`attributeName`.noReroll20   _(prevents rerolls on a 20 regardless of adds)_

## Defenses
* system.defenses.dodge.mod
* system.defenses.meleeWeapons.mod
* system.defenses.unarmedCombat.mod
* system.defenses.intimidation.mod
* system.defenses.maneuver.mod
* system.defenses.taunt.mod
* system.defenses.trick.mod
* system.defenses.all.mod _(applies to all 7 .mod values above)_
* system.defenses.physical.mod _(applies to dodge, meleeWeapons and unarmedCombat)_
* system.defenses.interaction.mod _(applies to intimidation, maneuver, taunt, trick)_
* system.defenses.toughness
* system.defenses.armor
* system.defenses.soak.shock _(number; if present then a SOAK can be done by paying this amount of shock instead of a possibility)_

The following two modify the shock/wounds actually inflicted when this type of damage is received by the Actor. The `mod` value is ADDED to the amount taken, so use the "SUBTRACT" option if you want to reduce the amount of shock/wounds taken.
* system.defenses.shock.mod
* system.defenses.wounds.mod

## Move
* system.other.moveMod
* system.other.runMod

## Health
* system.fatigue
* system.shock.max
* system.wounds.max

## Skills (modified for computation with modified attributes)
* system.skills.`yourSkillHere`.adds
* system.skills.`yourSkillHere`.mod  _(for when the modification does not change the adds)_
* system.skills.`yourSkillHere`.damageMod
* system.skills.`yourSkillHere`.baseAttribute
* system.skills.`yourSkillHere`.noReroll20   _(prevents rerolls on a 20 regardless of adds)_
* system.skills.`yourSkillHere`.isFav (Override to _false_ for not favored and _true_ for favored)
* system.skills.`yourSkillHere`.unskilledUse

<details>
<summary><h2> Full `yourSkillHere` List</h2></summary>
airVehicles<br>
alteration<br>
apportation<br>
beastRiding<br>
computers<br>
conjuration<br>
divination<br>
dodge<br>
energyWeapons<br>
energyWeapons<br>
evidenceAnalysis<br>
faith<br>
find<br>
fireCombat<br>
firstAid<br>
heavyWeapons<br>
kinesis<br>
landVehicles<br>
language<br>
lockpicking<br>
maneuver<br>
medicine<br>
meleeWeapons<br>
missileWeapons<br>
persuasion<br>
precognition<br>
profession<br>
reality<br>
scholar<br>
science<br>
stealth<br>
streetwise<br>
survival<br>
taunt<br>
telepathy<br>
tracking<br>
trick<br>
unarmedCombat<br>
waterVehicles<br>
willpower
</details>

For custom skills, `yourskillhere` is the slugified version of the skill name (which is displayed in the custom skill edit dialog).

## Damage
When an Item (weapon/power) is used for an attack, the following four attribute keys can be used to modify the test specifically:
* test.damage
* test.weaponAP
* test.wounds
* test.shock

`damageMod` can be applied to any attribute or skill to add an additional amount of damage when a particular attribute or skill is used in a damaging attack (either weapon or power). If both a skill and its attribute have a damageMod then both damageMods will be added to the inflicted damage.

## Others
* system.other.maxDex
* system.other.minStr
* system.other.cosm
* system.axioms.magic
* system.axioms.social
* system.axioms.spirit
* system.axioms.tech
* system.other.possibilities.perAct  _(the number of possibilities received at the start of each act)_
* system.targetModifiers.darkness   _(e.g. set to add 4 to emulate Darkvision)_
* system.testOverride.<testType>.<field>  _(override specific fields in a test before the dialog is displayed)_

## For vehicle
* system.passengers
* system.topSpeed.kph
* system.maneuver
* system.toughness _(on or after 3.7.0, it's system.other.toughness)_
* system.armor

### _(Deprecated)_ Armor/Defense against specific types of damage

_(These are actually redundant now, since their behavior can be replicated by setting the `Defend Against Trait` field of an Active Effect to the corresponding damage trait and the changes modify `system.defenses.toughness` or `system.defenses.armor`.)_

The following Armor/Defense on the target apply when the Item being used for the attack has the corresponding "X Damage" trait.

**xxxArmor** adds to the Armor rating of the defender.

**xxxDefense** adds to the defense of the defender.

* system.defenses.damageTraits.energyArmor
* system.defenses.damageTraits.energyDefense
* system.defenses.damageTraits.fireArmor
* system.defenses.damageTraits.fireDefense
* system.defenses.damageTraits.forceArmor
* system.defenses.damageTraits.forceDefense
* system.defenses.damageTraits.iceArmor
* system.defenses.damageTraits.iceDefense
* system.defenses.damageTraits.lightningArmor
* system.defenses.damageTraits.lightningDefense