Torg Eternity adds an additional tab to core Foundry's [scenes](https://foundryvtt.com/article/scenes/) config dialog.

<img width="563" height="200" alt="image" src="https://github.com/user-attachments/assets/547a8a9b-04bf-4f33-9ab3-7278302f92f0" />

The "Cosm" tab is used to configure which cosm(s) are active in the scene (zone).

The nature of the zone is defined as one of: dominant, mixed, pure.

Unless the zone is pure, a second cosm can be defined for the zone.

The configured cosms are used to determine which table tents are available from the scene navigation panel.

The configured cosms define the axioms which will be checked when checking for disconnection triggered by a **Surge** drama card, as well as defining which equipment/abilities can be used while the Actor is disconnected. (The second zone's axioms are only used when it is a Mixed zone, not a Dominant zone).

The configured cosms also determine whether a second Possibility can be spent on a skill check.  (these can be configured by changing `CONFIG.torgeternity.actionLawCosms`)