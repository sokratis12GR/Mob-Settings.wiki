Settings are stored in `config/mobsettings-common.toml`.

| Setting                |Format                                                              |Description                                       |
| ---------------------- |-------------------------------------------------------------------- |------------------------------------------------- |
| <code>dropOnlyOnPlayerKill</code> |<code>true</code> / <code>false</code>                              |Only give extra drops when a player gets the kill |
| <code>removeDrops</code> |<code>entity&#124;item&#124;[chance]&#124;[dimension]</code>                       |Remove items from normal drops                    |
| <code>extraDrops</code> |<code>entity&#124;item&#124;[count]&#124;[chance]&#124;[looting]&#124;[dimension]</code>     |Add extra item drops                              |
| <code>removeSpawns</code> |<code>entity&#124;[dimension]&#124;[biome]&#124;[percent]</code>                   |Remove or reduce natural biome spawns             |
| <code>addSpawns</code> |<code>entity&#124;[dimension]&#124;[biome]&#124;weight&#124;[minGroup]&#124;[maxGroup]&#124;[useSpawnRules]</code> |Add natural biome spawns              |
| <code>spawnGroupSizes</code> |<code>entity&#124;[dimension]&#124;[biome]&#124;minGroup&#124;[maxGroup]</code>    |Change group size of existing spawns              |
| <code>attributeOverrides</code> |<code>entity&#124;[dimension]&#124;attribute&#124;value</code>                  |Change a mob's base attributes                    |
| <code>damageModifiers</code> |<code>entity&#124;[dealt]&#124;[taken]&#124;[dimension]</code>                    |Multiply damage a mob deals and/or takes          |
| <code>experienceModifiers</code> |<code>entity&#124;[dimension]&#124;multiplier</code>                      |Multiply the experience a mob drops               |
| <code>despawnRanges</code> |<code>entity&#124;range&#124;[dimension]</code>                               |Set despawn distance from players                 |
| <code>lightSpawnRestrictions</code> |<code>entity&#124;[minLight]&#124;[maxLight]&#124;[dimension]&#124;[biome]</code>  |Limit natural spawns by light level               |
| <code>maxGroupPlacement</code> |<code>1</code> to <code>128</code> (default <code>64</code>)                     |Largest group `addSpawns` or `spawnGroupSizes` can place |
| <code>experimentalInspectScreen</code> |<code>true</code> / <code>false</code> (default <code>false</code>)  |Make `/mobsettings inspect` open a screen instead of printing to chat |

Fields in `[brackets]` are optional: leave them off the end of a line, or write `?` to skip one and set a later field. `entity` can be an entity ID, an entity tag (`#namespace:tag`), `modid:*` or `*`. `biome` can be a biome ID, a biome tag (`#namespace:tag`) or `*`.

See [[Writing Rules]] for the general syntax rules, and [[Custom Mob Drops]], [[Custom Mob Spawning]] and [[Mob Stats and Behavior]] for detailed examples of each setting.

## Group Size Limit

Groups from `addSpawns` and `spawnGroupSizes` are placed by Mob Settings rather than vanilla (which stops at around 4). A whole group is placed at once and the mob cap is only checked beforehand, so a very large group can push past the cap and cause a short lag spike. `maxGroupPlacement` caps this. Older configs set above 128 are reset to 64.

## Applying Changes

*   `removeSpawns`, `addSpawns` and `spawnGroupSizes` apply after reloading the world (or restarting the server). The config screen will prompt you.
*   All other settings apply as soon as the config is saved.
*   Invalid entries are logged as a warning with the reason, so you can find out why a line isn't working.

## Multiplayer

The server's config decides how mobs behave. Edit the config file on the server; the in-game screen edits your local copy. Players who aren't operators get a notice instead of the config screen, since their local config has no effect there.

## Config Upgrades

Older config files are upgraded automatically the first time they load. Spawn and attribute lines without a dimension are rewritten with a `*` dimension and mean the same as before. The `configVersion` setting tracks this, so please don't edit it.

Configs from older Minecraft versions also go through this once: vanilla entity and item IDs, item data in `addSpawns` equipment, and attribute IDs (for example `generic.max_health` becomes `max_health`) are renamed to their current names. Modded IDs, wildcards and tags are left as written, and a line that can't be upgraded is kept unchanged. The hidden `dataVersion` setting tracks which version the file was upgraded for.
