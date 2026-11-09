The layout of the card is slightly different depending on the state of the `Highest DN` game setting:
- LEFT _(first)_ - When OFF, the check result is displayed locally for each target.
- RIGHT _(second)_ - When `Highest DN` game setting is ON the results are displayed more prominently near the top of the chat card.

<img width="372" height="460" alt="image" src="https://github.com/user-attachments/assets/dd387329-5444-43f3-83df-c061fbbdfdec" /><img width="379" height="493" alt="image" src="https://github.com/user-attachments/assets/7574914d-50e1-44c1-a3e0-f1b6a7031b7c" />

In the following, "attacker" is used to refer to the Actor performing the skill check.

## Attack Buttons

After the initial dice roll, various options will be made available to modify the die result.

_(Note that when performing a **Multi-Action**, the Favored, Possibility, Up, Hero and Drama buttons will not appear for the 2nd and later actions of that multi-action. This is because the multi-action uses a single die total for resolving all actions. But the "+3" button remains available since different +3 cards might affect only some of the actions.)_

### Draw Destiny
Displayed when an Approved Action has been performed, to draw a destiny card for the attacker.

### Vulnerable
For `Unwieldy` weapons which fail to hit, marks the attacker as Vulnerable (or Very Vulnerable if already Vulnerable).

### Favored
A favored button will appear if your roll is favored (skills mainly). The Second roll is kept.

As soon as you modify the roll through one of the other buttons, this option disappears.

### Disfavored
Beware, the disfavored behaviour is live, first reroll will be cancelled.

### Possibility
Spend a possibility to modify the roll.

Hold `Shift` to roll the possibility WITHOUT applying a minimum of 10 to the roll.

Hold `Ctrl` to choose to spend a COSM-specific Possibility instead of one of the base pool (the ensuing dialog will allow you to also NOT apply the minimum of 10, if required).

When in the *Nile Empire* the Possibility button will remain to allow for the Law of Action to be applied. Pressing the Possibility button a second time will roll Possibility again, and apply only the higher of the two possibility totals to the *die total*. (The Law of Action applies to any cosm listed in `CONFIG.torgeternity.actionLawCosms`.)

### UP
Take advantage of UP available from the active Drama Card (or elsewhere), by adding an additional (exploding) dice roll to the *dice total*.

### Hero
Indicate that a "Hero" card was played to modify the result (by making another possibility addition).

### Drama
Indicate that a "Drama" card was played to modify the result (by making another possibility addition).

### +3 Card
Indicate that one of the many "+3" cards were played to add 3 to the *skill total* (after the Torg Bonus has been determined).

## Target Buttons

### Ping
The Ping button will ping the target on the canvas (modifier keys will perform their normal Foundry function).

### BD
Used by the attacker to add one rolled BD to the damage inflicted on the target.

Holding the `Shift` key to roll two BD and take the higher result.

### Soak
Makes a Reality skill roll, gives the result of Soaking in a new chat message. Pressing the "Apply Soak" button in the soak result will update the original skill check chat message.

### +Damage
It allows to players to apply damages printed on the card to their own character. (or any if done by GM).

You need to ``target`` your token for that.

Hold the `Shift` key and click on the button to modify the number of wounds and/or soak inflicted by the attack.

### +Effect
Applies the Active Effects to the target (which were marked as "Transfer on Attack/Outcome").

### Stymied
Marks the target as Stymied (or Very Stymied if already Stymied). (e.g. Interaction Attack, or weapon with 'stagger' trait)

### Vulnerable
Marks the target as Vulnerable (or Very Vulnerable if already Vulnerable). (e.g. Interaction Attack)

### Backlash
Applies 2 shock to the attacker.

### Reduced Backlash
Applies 1 shock to the attacker.

### Headache ! (Backlash3)
Applies `stymied` to the attacker.

### Reconnect
Displayed if an attempt to reconnect was successful. It removes the 'disconnected' state from the attacker.