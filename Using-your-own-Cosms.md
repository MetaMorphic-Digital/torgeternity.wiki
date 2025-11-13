Torg Eternity is getting closer to being able to support completely custom Cosms.

Here are some notes on how to configure a module to define new Cosms:

The hook `torgSetupCosms(config)` can be used to modify the available cosms (config will eventually become `CONFIG.torgeternity`)

- `config.axiomByCosm` should have one property per cosm, defining the magic, social, spirit and tech levels (see `config.js`)

- `config.cosmPossyIcons[cosm]` - full path to icon for scene icons (see `config.js`)

- `config.cosmPossyLargeIcons[cosm]` - full path to icon for Cosm Possibilties dialog (see `config.js`)

You will need to set up the translations and CSS appropriately (e.g. search for livingLand in existing .css and lang/en.json files and copy accordingly)

- CSS: `#scene-navigation .cosm-card .{cosmname} {background-image: url('path to cosm tent') }`

- LANG: `torgeternity.cosmDecks.{cosm}`, `torgeternity.cosms.{cosm}`, `torgeternity.cosms.{cosm}PossLink`, `torgeternity.cosms.{cosm}PossLink2`

Update game setting `('torgeternity', 'deckSetting')` with your own decks for your own realms (settings.js)

Note that when dragging a Threat actor onto the scene, if the the token image path start with `systems/torgeternity/images/characters/threat` then it will get renamed to `systems/torgeternity/images/characters/threat-{cosm}`

Search for `livingLand` in torgeternity.css, en.json and the *.js files to see what needs customising in your own code.
