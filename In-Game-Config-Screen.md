Open **Mods → Mob Settings → Config** to edit every option without touching the file.

*   Each rule is shown as a plain sentence, like _"Zombie drops 2 Diamond (25% chance)"_.
*   Pick mobs, items, dimensions, biomes and tags from searchable lists instead of typing IDs.
*   Attributes are filtered to the ones the chosen mob actually has, and each shows its allowed range and the mob's normal value.
*   Extra drops and added spawns have a dedicated "..." data editor for item components (enchantments, custom name, damage, unbreakable) or entity data (equipment per slot with its own drop chance, custom name, persistence, and any other NBT), with copy/paste support for whole `/give` or `/summon` command text.
*   Optional fields can be left blank, and the sentence shows the default they use.
*   Hover any field for an explanation of what it does.
*   Invalid entries are highlighted in red, so mistakes are easy to spot.
*   The entry editor fits rules with many fields, even on smaller screens.
*   The title shows where you are, like _"Mob Settings › Remove Spawns › Edit line 3"_, and a yellow ● marks a list with unsaved changes. Leaving with unsaved changes asks whether to save, discard or keep editing.

## Copy and Paste

Every rule list can copy one line or all of them, and paste lines from the clipboard. Hover **Paste** to preview what's on the clipboard. After pasting you'll see what was added, what was already there and what was invalid; hover that message to see why lines were skipped.

Lines move between lists too. Copy some `extraDrops` lines and paste them into `removeDrops`, and the entity, item and dimension carry over, with defaults filled in for any missing numbers (for example weight 10 and group 1–4 for `addSpawns`). Lines copied straight out of the `.toml` file, quotes and commas included, paste fine as well.

## Add from List

`extraDrops`, `removeDrops`, `addSpawns` and `removeSpawns` have an **Add from list** button. Pick a mob, then pick from lines built from the opposite list. For example, `removeDrops` offers lines made from your `extraDrops`, and `removeSpawns` and `removeDrops` also offer an "Everything" line for that mob.

Operators also get the mob's real loot table or spawn locations from the server. The mob list shows how many drops, biomes and config lines each mob has, and hides mobs with none. In a world, only operators can use this button.

Everything is saved to the same config file, so you can mix the screen and manual editing freely.
