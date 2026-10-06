Hovering over the name of the scene in the scene nav panel at the top of the screen will present a tooltip showing the Axioms currently active in the scene.

Hovering over a cosm icon in the scene nav panel will show the cosm card for that cosm.

## Scene Config Dialog
Torg Eternity adds an additional tab to core Foundry's [scenes](https://foundryvtt.com/article/scenes/) config dialog.

<img width="596" height="378" alt="image" src="https://github.com/user-attachments/assets/0376dea7-3734-49e6-bd53-dd28d8c68391" />

The "Cosm" tab is used to configure the cosms which are relevant to the zone represented by this zone.

The nature of the zone is defined as one of: Dominant, Mixed, Pure.

Unless the zone is Pure, a second cosm can be defined for the zone.

The configured cosms are used to determine which table tents are available from the scene navigation panel.

The configured cosms define the axioms which will be checked when checking for disconnection triggered by a **Surge** drama card, as well as defining which equipment/abilities can be used while the Actor is disconnected. (In a **Mixed** zone, the axioms are the higher from either zone.) The contradiction case (1 or 4) is displayed as a superscript on Item names on the Actor sheet.

The configured cosms also determine whether a second Possibility can be spent on a skill check, such as allowed by the **Law of Action** in the Nile Empire.  (these can be configured by changing `CONFIG.torgeternity.actionLawCosms`)

The Axioms displayed in the cosm tab will be reset whenever the selected cosms are changed, but they can be manually adjusted by the GM afterwards if a non-standard set of axioms are required for the scene. (e.g. if they are in a cosm which isn't configured in the game system.)

## Region Behaviors
### Apply Active Effects (Torg)
This behavior extends the core `Apply Active Effects` behavior to allow the tokens to be restricted to a specific disposition (Friendly, Neutral, Hostile, Secret). This behavior is used internally for effect auras.
### Replace Zone Axioms
A region with this behavior will override the scene's axioms within the region to affect all tokens which are inside the region - this might result in the Disconnect range changing on equipped items and perks.