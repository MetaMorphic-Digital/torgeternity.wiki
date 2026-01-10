_(Legacy information)_

(NOTE: currently, you _cannot_ modify effects in an item once it is embedded in an actor. Item modifications must be made before you drag them onto an actor. But you can modify the effect transferred by the item on the character, it won't update the item's effect)<br>
(One thing important is that when you change a value on a sheet (attribute/adds increase by spending xp for example), **disable** any effects potentially affecting it, or nothing would really change.)

Starting from 2.9.4 , effects on attributes are taken into account for skills, modifying a skill becomes less intuitive **skill.value can no more** be "effected".<br>The best way to do it is modify the **skill.adds**.<br>It affects also defenses, and a new variable must be used.

The following stats are modifiable through the Effects tabs for items and actors:

## Attributes (before 3.8.0)
* system.attributes.charisma
* system.attributes.dexterity
* system.attributes.mind
* system.attributes.spirit
* system.attributes.strength

## Attributes (after 3.8.0)
* system.attributes.charisma.value
* system.attributes.dexterity.value
* system.attributes.mind.value
* system.attributes.spirit.value
* system.attributes.strength.value

### For all attributes you can set Favored (example)
* system.attributes.mindIsFav (Override to 1 for favored)
* (works with each attributes, adding ``IsFav``)

## Defenses
* defenses.dodge.mod
* defenses.meleeWeapons.mod
* defenses.unarmedCombat.mod
* defenses.intimidation.mod
* defenses.maneuver.mod
* defenses.taunt.mod
* defenses.trick.mod
* defenses.toughness.mod
* defenses.armor.mod

## Move
* system.other.moveMod
* system.other.runMod

## Health
* fatigue
* system.shock.max
* system.wounds.max

## Damage
* unarmed.damageMod (only for the hardcoded unarmed attack)
* system.unarmedDamageMod 
* test.damage
* test.weaponAP

## Skills (modified for computation with modified attributes)
* system.skills.[yourSkillHere].adds
* system.skills.[yourSkillHere].isFav (Override to _false_ for not favored and _true_ for favored. Mind the lower case! _"True"_ will not work!)
 - If you do have a skill that isn't allowed to roll unless it's learned, add an additional line with: 
   - system.skills.(skillname).unskilledUse
   - Change mode: Override
   - Effect value: 1
* system.skills.airVehicles.adds
* system.skills.airVehicles.isFav
* etc

<details>
<summary><h2> Full Skills-List</h2></summary>
<p>airVehicles</p>
<p>alteration</p>
<p>apportation</p>
<p>beastRiding</p>
<p>computers</p>
<p>conjuration</p>
<p>divination</p>
<p>dodge</p>
<p>energyWeapons</p>
<p>energyWeapons</p>
<p>evidenceAnalysis</p>
<p>faith</p>
<p>find</p>
<p>fireCombat</p>
<p>firstAid</p>
<p>heavyWeapons</p>
<p>kinesis</p>
<p>landVehicles</p>
<p>language</p>
<p>lockpicking</p>
<p>maneuver</p>
<p>medicine</p>
<p>meleeWeapons</p>
<p>missileWeapons</p>
<p>persuasion</p>
<p>precognition</p>
<p>profession</p>
<p>reality</p>
<p>scholar</p>
<p>science</p>
<p>stealth</p>
<p>streetwise</p>
<p>survival</p>
<p>taunt</p>
<p>telepathy</p>
<p>tracking</p>
<p>trick</p>
<p>unarmedCombat</p>
<p>waterVehicles</p>
<p>willpower</p>
</details>

## Others
* system.other.maxDex
* system.other.minStr
* system.other.cosm
* system.axioms.magic
* system.axioms.social
* system.axioms.spirit
* system.axioms.tech
* system.other.possibilities.possMod

## For vehicle
* system.passengers
* system.topSpedd.kph
* system.maneuver
* system.toughness (on or after 3.7.0, it's system.other.toughness)
* system.armor

# New chat cards

## Favored
A favored choice will appear if your roll is favored (skills mainly).
As soon as you modify the roll (possibility/+3 card etc...) the option disappears.
Second roll is kept.

## Disfavored
Beware, the disfavored behaviour is live, first reroll will be cancelled.

## Damages
### ``Apply damage``
It allows to players to apply damages printed on the card to their own character. (or any if done by GM)<br>
You need to ``target`` your token for that.<br>
If damage adjustement is needed (soak, reduce or ignore shock for example) you can right-click the shortcut.
### ``Soak damage``
Makes a Reality skill roll, gives the result of Soaking in ChatNote, then you can right-click the Apply damage and modify the values.
***