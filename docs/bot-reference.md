# MiniDruidMana - bot reference

Version 1.8.2. Interface versions: 120107, 120105, 120100, 16001, 50504, 40402, 38002, 38000,
30405, 20506, 11509 (retail plus the classic client lines).
Saved variables: MiniDruidManaDB (account-wide).

## What it does

The five second rule marker works for every mana class. The rest is for
druids only: shows a small extra mana bar attached below the default
player frame's power bar while you are in a form whose power is not mana
(cat, bear, moonkin, etc.), so you can watch your mana while shapeshifted.
Useful for stealth drinking, deciding whether you can shift out to heal, and
classic powershifting.

## How it works

- The extra mana bar loads only if the character is a druid (class check at
  login). Other classes get only the five second rule marker.
- The bar shows whenever UnitPowerType("player") is not mana and hides when
  your primary power is mana (caster form / Restoration).
- Anchored below the default PlayerFrame mana bar (handles both the classic
  and retail frame layouts, with a generic fallback position on unknown
  layouts). Only the default Blizzard player frame is supported.
- Bar fill is your current mana out of max mana.
- On retail layouts the bar sits in the slot Blizzard uses for its own
  alternate power bar, and the player frame switches to Blizzard's matching
  frame art while the bar is shown. On classic layouts the bar uses the
  border from Blizzard's classic alternate mana bar.
- Stays hidden while Blizzard's own alternate mana bar is visible (retail
  Balance in Moonkin form, and cat or bear form on Wrath, Cata, and Mists
  Classic), since that bar uses the same slot.
- On retail layouts the addon also nudges the container that holds combo
  points down 5 pixels so the bar does not overlap it.
- On Classic Era, Burning Crusade, Wrath Classic, and Classic Forever only, a thin marker
  sweeps across the mana bar for five seconds after a cast that costs mana,
  with the seconds left beneath it (the five second rule). This works for
  every class that uses mana. It sits on the addon's bar when shown, else
  Blizzard's alternate mana bar, else the player frame's mana bar, and never
  on a rage or energy bar. Retail, Cata, and Mists have no such rule.
- Updates on power changes, shapeshift form changes, entering world, Status Text setting changes, and hover.

## Settings

Open with a slash command or Options -> AddOns -> MiniDruidMana.

| Setting | Type | Default | Effect |
|---|---|---|---|
| Always show text | checkbox | off | The text follows the game's Interface -> Display -> Status Text setting. When that is None, the text shows on mouseover, and this option keeps it visible instead, as percentage and value. |
| Show five second rule | checkbox | on | Shows the five second rule marker on the mana bar after a cast that costs mana. Only offered on Classic Era, Burning Crusade, Wrath Classic, and Classic Forever. |

## Slash commands

/minidruidmana, /minidm, /mdm - all open the settings panel.

## Troubleshooting

- "No bar appears": the bar only exists for druids, and only shows while your
  current power type is not mana. In caster or Restoration form it hides.
- "I use ElvUI / another unit frame addon": the bar anchors to the default
  Blizzard PlayerFrame; if that frame is hidden or replaced the bar will not
  be visible where expected.
- "I want numbers on the bar": set Interface -> Display -> Status Text to
  Numeric Value, Percentage, or Both, or turn on "Always show text" in the
  settings. Hovering the bar shows the text either way.
