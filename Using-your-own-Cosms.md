Torg Eternity is getting closer to being able to support completely custom Cosms.

Here are some notes on how to configure a module to define new Cosms:

The hook `torgSetupCosms(config)` can be used to modify the available cosms (config will eventually become `CONFIG.torgeternity`)

- `config.axiomByCosm` should have one property per cosm, defining the magic, social, spirit and tech levels (see `config.js`)

- `config.cosmPossyIcons[cosm]` - full path to icon for scene icons (see `config.js`)

- `config.cosmPossyLargeIcons[cosm]` - full path to icon for Cosm Possibilties dialog (see `config.js`)

You will need to set up the translations and CSS appropriately (e.g. search for livingLand in existing .css and lang/en.json files and copy accordingly) (replace "COSM" in the following with the key for each of your custom cosms).

- CSS: `#scene-navigation .cosm-card .COSM {background-image: url('path to cosm tent img') }`

- LANG: `torgeternity.cosmDecks.COSM`, `torgeternity.cosms.COSM`, `torgeternity.cosms.COSMPossLink`, `torgeternity.cosms.COSMPossLink2`

(cosmPossLink is the UUID of a page to open when the cosm name is clicked in the Possibility dialog.)

You will want to rename the relevant **Cosm Decks** to match your new cosms (or provide your own cosm decks).

Note that when dragging a Threat actor onto the scene, if the the token image path start with `systems/torgeternity/images/characters/threat` then it will get renamed to `systems/torgeternity/images/characters/threat-{cosm}`

Search for `livingLand` in torgeternity.css, en.json and the *.js files to see what needs customising in your own code.

If you want to simply add more cosms to the existing cosms, then add your new cosm to the variables as another property.

It is recommended to use [camelCase](https://en.wikipedia.org/wiki/Camel_case) as the property name for your new cosm (keeping it to only letters without spaces or other punctuation).

## Example
Using the following in your own module (called "my-torg-cosms" in the below code) to replace the default cosms with your own cosms:

```js
Hooks.on('torgSetupCosms', (config) => {
  config.axiomByCosm = {
    planetMars: {
      magic: 9,
      social: 23,
      spirit: 10,
      tech: 23,
    },
    planetVenus: {
      magic: 4,
      social: 24,
      spirit: 8,
      tech: 24,
    },
  };

  // Assign an icon for each cosm to appear in the Possibility selection dialog
  // Assign an icon for each cosm to appear on hover in the Possibility selection dialog
  Object.keys(config.axiomByCosm).forEach(cosm => {
    config.cosmPossyIcons[cosm]      = `modules/my-torg-cosms/images/small_possy_${cosm}.png`;
    config.cosmPossyLargeIcons[cosm] = `modules/my-torg-cosms/images/large_possy_${cosm}.png`;
  })
})
```

Or extend the existing list of cosms by adding `planetMars`...

```js
Hooks.on('torgSetupCosms', (config) => {
  config.axiomByCosm.planetMars = {
    magic: 9,
    social: 23,
    spirit: 10,
    tech: 23,
  };

  config.cosmPossyIcons.planetMars      = `modules/my-torg-cosms/images/small_possy_planetMars.png`;
  config.cosmPossyLargeIcons.planetMars = `modules/my-torg-cosms/images/large_possy_planetMars.png`;
})
```

A language file for both cases: 
```json
{
  "torgeternity": {
    "cosms" : {
      "planetMars": "Mars",
      "planetMarsPossLink": "Compendium.mymodule.journals.JournalEntry.PQRWfK8bsqZ10lY1.JournalEntryPage.acKaQTfdnskyvhwO",
      "planetMarsPossLink2": "mars-possibility-energy",

      "planetVenus": "Venus",
      "planetVenusPossLink": "Compendium.mymodule.journals.JournalEntry.PQRWfK8bsqZ10lY1.JournalEntryPage.acKaQTfdnskyvhwO",
      "planetVenusPossLink2": "mars-possibility-energy"
    },
    "cosmDecks": {
      "planetMars": "Mars Cosm Deck",
      "planetVenus": "Venus Cosm Deck"
    }
  }
}
```

A CSS style file, to define the images to use for the Scene icons and the Scene cosm tents in the scene navigation:
```css
#scene-navigation .cosm-icone {
  &.planetMars {
    background-image: url(images/cosm_icon_planetMars.png);
  }
  &.planetVenus {
    background-image: url(images/cosm_icon_planetVenus.png);
  }
}

#scene-navigation .cosm-card {
  &.planetMars {
    background-image: url(images/cosm_tent_planetMars.png);
  }
  &.planetVenus {
    background-image: url(images/cosm_tent_planetVenus.png);
  }
}
```