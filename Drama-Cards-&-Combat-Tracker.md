The current Drama Card is displayed at the top of the Combat Tracker

<img width="375" height="366" alt="image-drama-card" src="https://github.com/user-attachments/assets/001d0c35-39d9-40a6-bb24-7cbdb17b34cf" />

Below the image of the card is the information from the card.

# Approved Actions
The game system will attempt to automatically detect when an Approved Action has been performed.
An additional line will appear in the Chat message indicating whether a destiny card should be drawn (including for the DEFEND approved action applying to the target of an attack).
The detection specifically won't detect an attack if a skill is rolled from the Skills List of the Actor sheet. An attack needs to be made from the "Attacks & Powers" part of the sheet.

*No card is automatically drawn by the game system, the player should do this manually.*

# Conflict Line
Use the left-most button to select whether the scene is **Standard** or **Dramatic**.
The **"H:"** or **"V:"** button indicates the conflict line entry for that faction (heroes/villains).
A GM can click on the tick box on the combatant line to end that actor's turn.
A Player can click on the "End Turn" button at the bottom of the Combat Tracker to end their turn.

A GM must press the **conflict button** in the Combat Tracker to tell the game system to provide the following automation.

## Advantages

### Flurry
*"The heroes or villains get an extra turn this round. All characters on the side with Flurry take their normal actions, then everyone gets another complete turn. The additional movement doesn’t mean the character is super fast—it might just mean he took action while others hesitated."*

After all combatants have had their turn, the GM should press the **Keep** button at the bottom of the Combat Tracker to initiate a new turn without drawing a new Drama card.

### Inspiration
*"All the characters on this side immediately recover 2 Shock. Unconscious individuals wake up as part of this recovery."*

The GM should press the Inspiration button, and all actors of that faction **immediately** recover 2 shock.

### Up
*"An Up result gives each character on that side an additional roll. Add this to the first roll (and roll again if a 10 or 20 comes up as usual). Ups are rare and very powerful—use them to pull off epic attacks and Multi-Actions. Note that Up results are not Possibilities, so there’s no guarantee that the second die is a minimum of 10."*

After a Test Check is performed, the player can use the **Up** button in the chat card to roll the Up dice. If the hero/villain faction has UP on the conflict line then the button will be highlighted for that faction.

## Disadvantages

### Confused
*"Players may not use cards from their pools (see The Action Pool, below) during the round. They may still gain Destiny cards from Approved Actions or place them into their pool normally."*

The "play card" button in the Player's Hand is disabled for the Heroes.

The "play card" button is enabled again when the GM presses the **NEW** or **KEEP** buttons.

### Fatigued
*"Fatigue inflicts two points of Shock to every character on the afflicted side at the end of their turn. This represents exhaustion, fear, stress, bleeding or minor injuries that happen between more serious attacks. Some types of armor and equipment might increase the amount of Shock damage caused by a Fatigue result as well."*

When each actor of the corresponding faction **ends their turn** they will automatically suffer the amount of shock shown in the **Fatigue** box on their Actor sheet (default 2).

### Setback
*"Setbacks represent bad luck or wavering morale for the affected side. The Game Master should figure out a likely and unfortunate turn of events. Perhaps reinforcements for the other side show up or an environmental situation causes danger. If the GM doesn’t have something prepared, those who are Setback lose their next turn— they hesitate, are distracted, or are otherwise delayed."*

**No automation** - the GM will just have to do some work!

### Stymied
*"Everyone on this side becomes Stymied (−2 to all tests) until the end of their next turn."*

When the **GM presses the button**, all members of that faction are immediately given the **Stymied** condition which will last until the end of their turn as usual. (If the actor is already Stymied then they will become **Very Stymied**).

### Surge
*"Everyone on this side must check for Contradictions"*

When the **GM presses the button**, a Chat Card will be generated indicating the Disconnection chance for each Stormknight.

<img width="363" height="200" alt="image-drama-surge" src="https://github.com/user-attachments/assets/139f060b-a688-4609-a96c-567821ea7cba" />

Each player can click on the displayed dice roll in order to test for Disconnection.

## Dramatic Skill Resolution

The game system provides the ability define a DSR Journal Page and display information about the current DSR in the Combat Tracker.

### DSR Journal Page

The DSR journal page provides fields to specify the maximum number of rounds in which to achieve the DSR; fields to define the title of each step as well as the skill/attribute tests needed to pass each step. Text boxes are also provided which the GM can use to provide additional information for use during play. If the ownership of the DSR journal page is set to LIMITED, then players will only see the names of the steps and the skills required to achieve each step (the text is not displayed, in case it contains any spoilers).

<img width="621" height="692" alt="image" src="https://github.com/user-attachments/assets/8b184a9f-d84f-4767-ad0e-80b1394ad562" />

### Combat Tracker

Once a DSR journal page is dragged onto the combat tracker, the name of the DSR as well as the name of the current step and the skill/attribute checks required to succeed at the current step are shown in the Combat Tracker for easy access by all players. Clicking on the DSR details will open up the journal page for immediate viewing (assuming that the player has at least LIMITED ownership of the journal).

<img width="377" height="172" alt="image" src="https://github.com/user-attachments/assets/089a7833-6034-4864-99ec-af89b8ad7974" />

The "remaining rounds" field is automatically initialized to the maximum rounds configured in the DSR journal page, and is decremented whenever the NEXT or KEEP buttons is pressed. The field is editable in case it gets out of sync with the game (such as when KEEP is used to perform a FLURRY).
