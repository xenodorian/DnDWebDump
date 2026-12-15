# SESSION data schema

Everything the tracker shows comes from the `const SESSION = {...}` object at the top of the script in the HTML file.
To reuse the tracker for a new session, swap only that object (or rebuild with `src/build.mjs`).
Strings are plain text (no HTML). Dice written in text (`+4 to hit`, `2d6+3`) automatically become clickable roll buttons.

## Top level

```
SESSION = { meta, variants, party, creatures, encounters, beats, images }
```

- **meta**: `{ title, campaign, subtitle, slug, storageKey }`. Use a unique `storageKey` per session so saved state doesn't collide.
- **variants**: `[{ id, label }]`. The first is the default. With 2+ variants a global toggle appears. Variant ids are used by `variant` fields on blocks and loot items, and as roster keys. One variant means no toggle.
- **images**: `{ key: "data:image/jpeg;base64,..." }`. Creatures point to these keys, so swapping art means changing one key.

## party[]

`{ id, name, player, cls, url, hp, hpNow?, hpNote?, restNote?, ac, init, initAdv?, pp, speed, senses?, npc?, horse?,
  abilities?: {STR..CHA}, saves?, spellDC?, spellAtk?, attacks: [{ name, hit:"+5", dmg:"1d10+3", note? }],
  spells?: [{ label, text }], features?: [], items?: [], note?,
  resources?: [{ id, name, max, reset: "short" | "long" | "none" }] }`

`hpNow` sets starting current HP (otherwise `hp`). "Apply short rest" restores resources with `reset:"short"`. `npc:true` marks DM-controlled allies.

## creatures{ id: {...} }

`{ id, name, type, cr, xp, ac, acNote?, hp, hpDice?, speed, abilities:{STR..CHA}, skills?, senses?, extra?: [[label,text]],
  art?: imageKey, thumb?: imageKey, blurb?, boss?: true,
  traits: [{ name, text }], actions: [{ name, text, dynamic?: "multiattack" }],
  legendary?: { text, actions: [{ name, text }] }, dmNotes?: [],
  resources?: [{ id, name, max, kind?: "legendary" | "recharge", reload?: true, bloomBonus?, rechargeMin?, plusPerLimpHead? }],
  tools?: ["shortFuse"],
  heads?: { count, thresholds:[15,10], defaultThreshold, bloomHp, bloomAc, legendaryBase, legendaryBonus, multiattackMax } }`

- `art` and `thumb` are keys into `images`: the art shows in the stat block, the thumb on the switcher chip.
- Resources are pip trackers. `reload` adds a Reload button. `kind:"legendary"` resets per round. `kind:"recharge"` adds a d6 recharge roll (`rechargeMin`).
- `heads` enables the Anthokyon mechanic (limp-head toggles, damage-threshold prompt, automatic phase 2). Omit it for ordinary creatures.
- `tools:["shortFuse"]` adds the Powder Monkey's Short Fuse d6 button (needs a `dynamite` resource).

## encounters{ id: {...} }

`{ title, rosters: { "<variantId>" | "*": [{ creature, count }] }, info?: { "<variantId>" | "*": { label, difficulty } },
  morale?: { leader: creatureId, dc, save: "WIS", text } }`

Use a variant id as a roster key for variant-specific rosters, or `"*"` for the same roster in every variant. `morale` adds the morale-check panel.

## beats[] (in play order)

`{ id, title, kind: "recap" | "setup" | "fight" | "after" | "rest", kindLabel?, encounter?: encounterId, summary?, blocks: [] }`

- `kind:"fight"` needs `encounter` and shows the creature switcher, stat block, trackers and initiative. `kind:"rest"` shows the Apply short rest panel.
- A beat's `encounter` is what Reset encounter and the keyboard shortcuts act on; set it on the setup, fight and aftermath beats.

### blocks

- Text: `{ title?, paras?: [], bullets?: [string | { text, optional?, tbd? }], style?: "read" | "warn", optional?, tbd?, variant? }`. `style:"read"` is a parchment read-aloud box.
- Loot: `{ type:"loot", title?, items: [{ id, name, url?, qty?, text?, note?, optional?, tbd?, variant? }] }`. Loot ids must be unique, because the checkbox state is saved under the id. Loot appears in the aftermath beat and in the Loot summary overlay.
- `variant` on a block or item hides it unless that variant is selected. `optional` shows an "optional" badge, and `tbd` shows a "DM TBD" badge.

## Build

`node src/build.mjs <session.json> <out.html> [images.json]` inlines the JSON (and images) into `src/app.html`.
Keyboard: arrows = prev/next beat, 1-9 = creature, P = party drawer, L = loot summary, Esc = close/blur.
