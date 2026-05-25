If you're a Sven Co-op mapper, just make a map for sven and I'll port it eventually. It's complicated to develop for this mod. If you want to try anyway, check these guides:

Wiki | Description
--- | ---
[Server Setup](https://github.com/wootguy/SevenKewp/wiki/Server-Setup) | Set up a local server set up for testing. Includes basic instructions for the automatic map conversion script.
[bspguy Porting Guide](https://github.com/wootguy/bspguy/wiki/Porting-Sven-Co%E2%80%90op-Maps-to-Half%E2%80%90Life) | Problems and solutions for porting Svengine maps to Half-Life. Focuses on solving crashes and overflows.
[Common Porting Problems](https://github.com/wootguy/SevenKewp/wiki/Common-Porting-Problems) | Solutions to common entity and gameplay problems when porting Sven Co-op maps.
[Entity Guide](https://github.com/wootguy/SevenKewp/wiki/Entity-Guide) | Documentation for entities unique to this mod.
[Custom Weapons](https://github.com/wootguy/SevenKewp/wiki/Custom-Weapons) | Guide for creating custom weapons.

If you do manage to create or port a map, tell me and we'll test it on [my server](https://wootguy.github.io/hlcoop_web/). I appreciate any help I can get. There are hundreds of maps left to port.

As a Sven Co-op mapper, the lower limits in Half-Life will be harder to deal with. The biggest pains are the lower model and Alloc Block limits. Use func_detail when possible and merge models into one to save on model slots. Scale up textures to reduce the Alloc Block count. The 8192 world leaf limit can also be a problem, but you need tons of world details to exceed that (io_v1, crystal_mission_1). The +/-4k world boundary is a somewhat soft limit, but players who don't use the custom client will thank you for not exceeding that (combat effects look proper, less net data, player sprays work). 

The FGD for this mod can be downloaded here: [hlcoop.fgd](https://github.com/wootguy/SevenKewp_data/blob/master/hlcoop.fgd). Use it together with the `sven-coop.fgd` or `half-life.fgd`.

# New mapping features
- Global sound/model replacement files can replace everything. Player movement sounds, default weapon sounds/effects, HUD selection sounds, etc. Stop adding weapon sounds to view model animations.
- `.res` files are obsolete. Don't bother making one. The mod knows how to precache everything clients need.

# Client commmands
Cheat commands useful for testing maps. The big 3 are `god`, `noclip`, and `impulse 101` for all weapons. You don't use the `cl_` versions here.

Command | Description
--- | ---
instakill | All your weapons do a million damage.
nodes | Toggles node graph visibility. Different colored lines represent each hull path.<br>Pink = HULL 2 monsters and smaller can pass.<br>Blue = HULL 1 monsters and smaller can pass.<br>Orange = HULL 3 npcs can pass.<br>Yellow = Flying monsters only.<br>Thick line = An entity blocks the path (door).
revive | Revive yourself
strip | Remove your weapons
trigger | Trigger something in front of you. Or, type in an entity name after this to trigger a targetname.
trigger0 | Same as trigger but with the OFF trigger mode.
trigger1 | Same as trigger but with the ON trigger mode.
trigger2 | Same as trigger but kills the entity. 

# New map CFG commands
CVar | Description
--- | ---
custom_ammo | Register a custom ammo entity. Takes a path to an ammo config as a parameter. Example: `custom_weapon aomdc/ammo_beretta` would load the config at `weapons/aomdc/ammo_beretta.txt`.
custom_ammo_alias | Add an alias for an ammo entity registered with `custom_ammo`. Useful for porting maps that use inconsistent classnames (`ammo_gun` and `ammo_Gun`).
custom_weapon | Register a custom weapon. Takes a path to a weapon config as a parameter. Example: `custom_weapon aomdc/weapon_axe` would load the config at `weapons/aomdc/weapon_axe.txt`. To override the class for a config, add a second parameter. For example, `custom_weapon aomdc/weapon_hammer weapon_hammer` would register the weapon using the custom class for `weapon_hammer` instead of the generic `weapon_custom_ini`. This is used to extend config-based weapons with new server-side logic.
custom_weapon_alias | Add an alias for a weapon registered with `custom_weapon`. Useful for porting maps that use inconsistent classnames (`weapon_gun` and `weapon_Gun`).
entity_remap | Replaces an entity class with something else. Takes `<old_classname>` and `<new_classname>` as parameters. For example, `entity_remap weapon_crowbar monster_zombie` would replace all crowbar entities with zombies.
hl_weapon_remap | Remaps a stock Half-Life weapon to a SevenKewp weapon. Takes `<hl_weapon_classname>` and `<sevenkewp_weapon_classname>` as parameters. For example, `hl_weapon_remap weapon_9mmhandgun weapon_aom_glock` would give a SevenKewp player an AOM glock if they tried to pick up a Half-Life glock.
hud_file | Overrides player HUD elements. You can replace or add new HL25-style icon sets here. The file format matches the default `hud.txt` file. Example: `hud_file path/to/custom_hud.txt`
include_cfg | Executes another map CFG. For porting large campaigns without duplicating cvars.
mp_bigmap | Must be set to 1 for maps that are bigger than the +/-4096 HL grid. Otherwise many effects won't work. Off by default to save precache slots. `bigmap` effects are very expensive network-wise, so don't port a big map that has lots of action outside of the +/-4k grid, otherwise you'll be seeing a lot of `Reliable channel overflowed`.
mp_blood_color_alien | Change the default color for alien blood ([engine palette index](https://github.com/wootguy/SC_AngelScript/wiki/Temporary-Entities#miscellaneous))
mp_blood_color_human | Change the default color for human blood ([engine palette index](https://github.com/wootguy/SC_AngelScript/wiki/Temporary-Entities#miscellaneous))
mp_blood_scale | Change the scale of blood effects
mp_explosionbug | Enables the broken explosion hit detection from vanilla HL (grenades in vents become mini nukes)
mp_flashlight | New value "2" enables opposing force nightvision.
mp_flashlight_charge | Multiplier for flashlight charge speed. 1 = 100%
mp_flashlight_drain | Multiplier for flashlight drain speed. 1 = 100%
mp_flashlight_size | changes the size of the flashlight Dlight effect.
mp_friendlyfire | Enables friendly fire.
mp_hud_color | Change the default HUD color. Values are 3 digit hex strings (`80F` = purple).
mp_keep_inventory | Works the same as the keep_inventory keyvalue for trigger_changelevel when set to 1. Kept inventory is added in addition to the map default, and health/armor is restored.<br><br>When set to 2, the exact state of the player is saved and loaded in the next map. That includes health, armor, active weapon, flashlight battery, and weapon clips. If the player ever dies, their equipment is reset to the map default.
mp_mergemodels | Set to 1 to merge most item world models and reduce model precache count.
mp_npcidletalk | Set to 0 to disable idle talking in monsters like OP4 grunts and scientists. Reduces precache count.
mp_objectboost | Enables the incredibly broken and fun pushable physics from steam_legacy
mp_one_pickup_per_player | Disables respawn on all weapons, ammo, and items. Each player can pickup the same item once. Dying and respawning resets the pickup limit for yourself.
mp_max_pvs_corpses | Limit the number of corpses in a VIS zone. A corpse that can see more than `sv_max_pvs_corpses` other corpses from its perspective will despawn some of those corpses.
mp_quakemap | Aligns monsters and player corpses to the floor, and disables player ducking. Does not fix living players sinking into the ground. Use with Quake 1 BSPs.
mp_soundvariety | Limits sound variety to reduce precache count. 3 = max of 3 sounds per action per monster. 10 is a good starting point to nerf the talking monsters. Then try 3, then 2. 1 will probably be annoying.
mp_startflashlight | Sets whether or not to start with a flashlight, and the starting battery level. Examples:<br>50 = start with 50% battery and a flashlight<br>0 = start with 0% battery and a flashlight.<br>-1 = start with 0% battery and NO flashlight.<br>-51 = start with 50% battery and NO flashlight
mp_use_only_pickups | Forces all weapons, ammo, and items to be use-only
mp_weaponhands | Sets the default weapon view model hands.<br>`op4` = Opposing Force hands<br>`bshift` = Blue Shift hands.
sv_ledgesize | How high a ledge can be for a monster to jump down and attack.
sv_stepsize | Change how tall a stair can be for players/monsters to step up without jumping.
sv_vis_test_limit | limits the amount of tests an entity can run to determine its visibility. This usually makes giant brush models visible everywhere in the map. Sometimes sprites are affected too. This greatly reduces CPU usage in some cases. Try values between 1000-8000 to troubleshoot. Set to 0 to disable.
weapon_hud_file | Globally change the default HUD path for a weapon. It works the same as setting a "custom sprite dir" on entities. Example: `weapon_hud_file my_map/weapon_shotgun` will set the default HUD file for `weapon_shotgun` to `sprites/my_map/weapon_shotgun.txt`.<br><br>HUD files are downloaded by the client, and the file name must match the weapon classname. So, to update the hud, make a versioned folder, don't just edit the text file nor rename it.

# The Nerfer

I'm irritated by maps that add respawning monsters, increased monster HP, or make slight damage adjustments for no good reason. Three new cvars were created to undo those changes across all maps. These aren't cvars I think mappers should be touching, but here's how they work.

CVar | Description
--- | ---
mp_bulletsponges| 0 = Never allow increased monster health.<br>1 = Always allow increased monster health.<br>2 = Allow increased monster health if there is a "good" reason for it (custom model, death trigger, osprey/apache with a targetname, glow effect, or 90000+ HP)
mp_maxmonsterrespawns | -1 = Allow monsters to respawn infinite times<br>0 = Never allow respawning monsters.<br> N = Allow monsters to respawn up to `N` times.
mp_skill_allow | 0 = Don't use custom skill file. 1 = Use custom skill file.

My defaults are `mp_bulletsponges 2`, `mp_maxmonsterrespawns 1`, and `mp_skill_allow 0`. Special exceptions are made for maps like `svencooprpg` where infinite monster respawns are a gimmick and can be stopped by destroying the spawner. I'll enable skill files in maps like sc_shogo_b where the gimmick of the map is that everything dies in 1 hit.

<details>
  <summary>More thoughts</summary>
  
  Attempting to balance maps via monster health and respawns is a fool's errand. Even if you subjectively succeed, it's just that one map that's balanced now. What about the other 3000? The server op should be handling this job, not every map author with their own preferences.

A minimum/maximum player limit set for each map could work too. 10x monster HP is actually fine if there are 30 players. When that's implemented, the nerfing stuff might go away. That would create a new problem though, where mappers/porters are upset that their map never comes up due to the minimum player limit. As a player I think that could be more fun though. On the rare days where there's a full server, I'm thinking "wow there's X players we should be playing Y map, and we finally have enough players for Z map!" ...and then the resident evil map comes up. Or some other slow map filled with cutscenes.
  
</details>