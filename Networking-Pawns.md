Reliably sending pawns (humans) is one of the most technically challenging parts of this mod. This page describes briefly how it works, and how it can go wrong.

## How it works
There isn't a great way to send RimWorld pawns over the network (that I could find). The method that is employed is just brute force with failsafes.
The mod will pull the data listed below and package it up into a networkable form. This is then sent, received on the other player's end, and used to reconstruct the pawn.

Inevitably (particularly with mods), it's possible that some data about the pawn will be missed, or worse even, the mod will fail to pull some data. This is a problem, particularly if the person who lent their colonist receives them back with data missing.

The way we deal with this is when you lend a colonist, they are still stored in your save in a despawned state. When you receive that colonist back, the data received is applied on top of the one still in your save file. This means any missed data, or data not viable to send (like social relations) are not lost.

Of course this system is far from flawless, and I encourage you to open an issue if you notice any data missing when sending/receiving colonists.

## What is sent?

- Name
- RimLink GUID (this globally identifies this pawn across any save)
- Age (biological, chronological)
- "KindDef"
- Melanin & SkinColor
- Body type
- Crown type
- Hair color
- Hair type
- Childhood
- Adulthood
- Gender
- Skills
  - Skill def
  - Level
  - XP
  - XP since midnight
  - Passion
- Traits
- (Items) Equipment
- (Items) Apparel
- (Items) Inventory
- Health conditions
  - Hediff def (health condition type)
  - Body part
  - Source
  - Age
  - Severity
  - *some other data depending on type of hediff (immunity, tend status, etc.)*
- Health state
- Work priorities
- Records (statistics)
- Inspiration (type, age, reason)
- Medical care level
- Hostility response mode
- Self tend enabled
- Schedule
- Needs
  - Need type
  - Need level
- Memories _(thoughts in needs tab that are "memories". memories involving another pawn aren't included)_
  - Thought def
  - Mood power factor
  - Age
  - Stage
- Royalty
  - Honor
  - Permit Points
  - Permits
  - Titles
  - Time since last decree
  - Allow room requirements
  - Allow apparel requirements
