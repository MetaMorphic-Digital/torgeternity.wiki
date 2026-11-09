_(System Version 13.26.x onwards)_

Some automation has been added to update the chat card as soon as the card is played from a hand. The automation for each card is set via the "Special Action" field in the Card Config dialog.

The automation can be skipped by holding the SHIFT key while clicking on the "Play Card" button.

In most cases, it looks for the most recent chat card for a Test by the Actor playing the card.

If no valid chat card is found, or the automation cannot be performed, then the card is still played (and will require manual operation by the player and GM).

### Second Wind
Recovers up to 5 shock, and removes K.O.

_This works without requiring any chat card_

_A future update might only remove K.O. if the Actor has current shock is the same as maximum shock (in case K.O. was inflicted by some other effect.)_

### +3 _(e.g. Action)_
The same as pressing the button in the chat card. _(Adds 3 to the Action Total)_

### +3 for Dexterity/Strength _(e.g. Adrenaline)_
Only automated if the system detects use of a Dexterity or Strength skill. _(Adds 3 to the Action Total)_

### +3 for Charisma/Mind/Spirit _(e.g. Willpower)_
Only automated if the system detects use of a Dexterity or Strength skill. _(Adds 3 to the Action Total)_

### Hero
The same as pressing the button in the chat card. _(Rolls a possibility die)_

### Drama
The same as pressing the button in the chat card. _(Rolls a possibility die)_

### +1 BD _(e.g Coup de Grace)_
If only one target is in the chat card, then the same as pressing the button in the chat card.

_This might change in the future to roll an extra BD for each target in a multi-target test_

## Future Possible Automation

### Seize Initiative
It needs to pass that request to the active GM to make the change.

### +3 to another _(e.g. Supporter)_
It needs to prompt user as to which Actor to help and then pass that request to the active GM to change.

## Macro Support
Each card can have a Macro associated with it (in each card's config window), which will be invoked when the card is played or discarded. The macro is passed the following parameters:
- `actor` - the Actor which played the card.
- `operation` - the operation that occurred, currently `play` or `discard` (in the future, this might also include `draw`, `pass`, etc.)
- `card` - the Card which triggered the macro.

# Hand Size
The Player Hand window has a button to automatically Refill the player's hand by drawing Destiny cards until the player's hand size is reached. The current number of destiny cards in the player's hand, and their hand size is displayed at the bottom of the hand window.

The default player hand size can be changed via the global value `CONFIG.torgeternity.defaultHandSize`.

A player's individual hand size can be changed by modifying the Actor's hand size attribute `system.handSize`.