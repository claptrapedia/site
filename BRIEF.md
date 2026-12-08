# Claptrapedia: site brief

This brief explains what Claptrapedia is, who it is for, what it contains and which pages and components it needs. It is for designing a template. It says nothing about the look and feel; that is the designer's call. It also says nothing about how the site is built.

You will be given a database dump and the images to work from. Use them for real names, numbers and text, so the design is shaped by real content rather than placeholder copy.

## What Claptrapedia is

Claptrapedia is a fan-made reference site for the Borderlands series of games. It is a catalogue of the game's loot and the world around it: every weapon, shield, grenade mod, class mod and artifact, the enemies that drop them, the places and missions where they turn up, and the characters who use them.

It is named after Claptrap, the series' talkative robot. The site is not affiliated with the makers of the games.

It covers the whole series. Borderlands 1 is filled in first; later games follow. Every game keeps its own entries: a gun that appears in two games is two separate entries, one per game, because its stats and drops differ.

## Who it is for

- **Players mid-game** who just picked up a gun and want to know what it is: is it rare, what does its red text mean, is it worth keeping.
- **Loot hunters** farming for one item: which boss drops it, where, in which playthrough or DLC.
- **Build planners** comparing class mods, skill bonuses, elements and parts.
- **Curious fans** browsing the series' gear, enemies and places.

People arrive from search engines looking for one specific thing, and then browse sideways from it. Most visits start on a single item or enemy page, not the home page.

## What makes it useful

- **Answers, not walls of text.** Each page leads with the short answer (what it is, where to get it) and keeps the detail below.
- **Everything is linked.** An item links to the enemies, places and missions it drops from; an enemy links back to everything it drops. A player can follow the chain either way.
- **Checked facts.** Where sources disagree, or a figure is disputed, the page says so in a short note instead of guessing.
- **The item card.** Borderlands shows every item as a card with its stats. The site shows that card image for each item, and the same numbers as readable text.

## What it contains (Borderlands 1, today)

| Content | Count | Notes |
| --- | --- | --- |
| Weapons | 149 | Pistols, revolvers, SMGs, shotguns, combat rifles, sniper rifles, rocket launchers and Eridian weapons |
| Shields | 36 | Standard, resistance, healing, burst, wave, nova and health boost |
| Grenade mods | 9 | MIRV, Contact, Sticky, Longbow, Proximity Mine and others |
| Class mods | 44 | 11 for each of the four characters |
| Artifacts | 16 | One per element, for each character |
| Enemies | 199 | Common mobs, named enemies and bosses |
| Locations | 76 | Zones and areas |
| Missions | 219 | Story and side missions |
| Characters | 4 | Roland, Lilith, Mordecai and Brick, with their skills |
| Manufacturers | 13 | Jakobs, Maliwan, Dahl, Torgue and the rest |
| DLCs | 4 | The Zombie Island of Dr. Ned, Mad Moxxi's Underdome Riot, The Secret Armory of General Knoxx, Claptrap's New Robot Revolution |

Images: a card image for every item, and a picture of every enemy.

## The things on the site, and what each one has

### Item (weapon, shield, grenade mod, class mod, artifact)

The heart of the site. An item page can have:

- **Name**, and which game and DLC it comes from.
- **Type and subtype**, for example Weapon, Shotgun.
- **Rarities**: the tiers it can spawn at. The tiers run common, uncommon, rare, epic, legendary and pearlescent. A unique has one; a generic gun can span several, such as common to epic.
- **Manufacturer**: the brand on the card. A class mod can have more than one.
- **Elements** it can spawn with, and the element strength range (x1 to x4).
- **The card image**, and an **example card** in text: the level it was seen at, and its numbers. For a weapon that's damage, accuracy, fire rate and magazine, with projectiles per shot when there is more than one. For a shield it's capacity and recharge rate. For a grenade mod it's damage. Some numbers have short help text explaining what they mean.
- **Stat ranges**: the lowest and highest a stat can roll, because the same item varies from drop to drop.
- **Red text**: the flavour quote printed in red on legendary and unique items (for example "Mad as a box of frogs"), and what it actually does. Some items have a white flavour line as well.
- **Card lines**: other lines printed on the card, such as "+25 ammo regen".
- **Prefixes**: the words that can appear before its name, such as Combustion in Combustion Hellfire.
- **Skill bonuses** (class mods): which of the character's skills it raises, and by how many points.
- **Parts** (weapons and shields): the slots (body, barrel, magazine, sight, stock, accessory and so on), the parts each slot can hold, and what each part changes, such as "+10% Damage". Some parts are always fitted. This is detail for build planners, so it suits a section further down the page.
- **Where to get it**: the enemies, locations and missions it drops from, and the general loot pools it can come from (for example "any SMG source"). This is one of the most important parts of the page.
- **Summary** (one sentence), **description** (a few paragraphs) and **notes** (quirks, bugs, disputed facts).
- **Other names** it has gone by, and **links** to outside pages about it.

Not every item has every part. A generic gun may have no card or no specific drop; a class mod has no card stats but has skill bonuses. The design should handle sections being absent without looking broken.

### Enemy

- Name, picture, game and DLC.
- **Kind**: a common mob, a named enemy or a boss.
- **Family** (Skag, Bandit, Crimson Lance, Rakk…) and **rank** (such as Badass), where it has them.
- Summary and description.
- **What it drops**: every item that lists it as a source.
- **Missions** that send you to fight it.

### Location

- Name, game and DLC, summary and description.
- **What drops there**: items found in that place.

### Mission

- Name, game and DLC, and whether it is a story mission.
- Summary and description.
- **Enemies you fight** in it.
- **Rewards**: items it gives.

### Character

- Name, class (Soldier, Siren, Hunter, Berserker) and game.
- **Skill trees**: three branches, each with its skills.
- **Action skill**: the ability they switch on (such as Roland's Scorpio Turret).
- **Class mods and artifacts** made for them.

### Skill

- Name, character, tree, kind and description.
- **Class mods that boost it.**

### Manufacturer

- Name and description.
- **Items they make.**

### Shared reference

Short glossary-style content that items link to: the rarity tiers, the elements (fire, shock, corrosive, explosive) and their effects, the item types and subtypes, the DLCs, enemy families and ranks, and the playthroughs.

## Pages the site needs

1. **Home**: what the site is, a way to search, a way into each game and each type of content, and some highlights (for example legendary or newly added items).
2. **Game hub**: one game's front door, Borderlands 1 for now, with its gear, enemies, places, missions, characters and DLCs.
3. **Browse lists**: weapons, shields, grenade mods, class mods, artifacts, enemies, locations and missions. These are long lists (around 150 weapons), so they need filters, for example:
   - **Items:** type, subtype, rarity, element, manufacturer, DLC and character.
   - **Enemies:** kind, family and DLC.
4. **Item page**, **enemy page**, **location page**, **mission page**, **character page**, **skill page** and **manufacturer page**, as described above.
5. **Search results**: across every kind of thing at once. People search by name, by an old name, or by a word such as "shotgun", "fire" or "Jakobs".
6. **Reference pages**: rarities, elements, DLCs and the like.
7. **About**: what Claptrapedia is, that it is fan-made, and how facts are checked.

## Components worth designing

- **Item card display**: the card image next to its numbers in text.
- **Rarity badge**, one for each tier. Rarity colours matter to players, who instantly recognise legendary orange or epic purple.
- **Element badge**, with the x1 to x4 strength.
- **Manufacturer label.**
- **DLC label**, shown wherever content comes from a DLC.
- **Red text block**: the quote, then a plain explanation of what it does.
- **Stat block with ranges.**
- **"Where to get it" list**, mixing enemies, places, missions and loot pools, each linking to its page.
- **Parts table**: slots, parts and what each changes.
- **Skill bonus list** for class mods.
- **Notes or disputed facts callout.**
- **Item tile and enemy tile** for lists, search results and "drops from" and "drops" sections.
- **Filter bar** for browse lists.
- **Global search.**
- **Breadcrumbs or game switcher**: the site will hold several games, so it should always be clear which game a page belongs to.
- **Empty states**: an item with no known drop source, an enemy that drops nothing notable.

## Tone of the content

The text is written for players: plain, direct, and in the game's own terms. It names things the way the game shows them, never as internal file names. It doesn't pad. The games' humour lives in the names and the red text; the site lets that speak for itself.
