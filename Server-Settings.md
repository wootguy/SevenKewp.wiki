New CVars in this mod used to configure the server. For map-specific CVars, see the [Map Configuration](https://github.com/wootguy/SevenKewp/wiki/Map-Configuration).

Command | Description
--- | ---
adminlistfile | Name of the admin list file (admins.txt).
mp_antiblock | Enables position swapping by holding your USE key while touching a player.
mp_antiblock_cooldown | How long a player needs to wait before swapping again after a "rude" swap. A rude swap is when you swap with someone who wasn't aware you were going to swap with them (they're not looking at you).
mp_barnacle_paralyze | If 1, disables your weapons while barnacled.
mp_chat_interval | Supress player chat messages sent faster than this (seconds).
mp_damage_points | Score points given per point of damage dealt.
mp_debug_tracers | Compare your client predicted tracers with the server tracers. For troubleshooting predicted hitscans.
mp_default_medkit | if 1, provide a medkit by default in every map.
mp_edictsorting | Sorts edict list by entity index priority. Allows many more entities to exist without overflowing the low client limits (1365 for legacy, 1665 for HL25).
mp_explosionbug | Enables the broken explosion hit detection from vanilla HL (grenades in vents become mini nukes)
mp_hevsuit_voice | Enable/disable the HEV suit voice.
mp_itemdespawntime | Time in seconds before dropped items despawn.
mp_itemrepicktime | Time in seconds before the same weapon can be picked up again from a spawner.
mp_killfeed | Control what shows up in the kill feed.<br>0 = Nothing.<br>1 = Player deaths.<br>2 = Player kills and deaths.<br>3 = Player and monster kills/deaths.
mp_maxitemdrops | Maximum number of items a player can drop before their older dropped items are despawned.
mp_min_score_mult | Minimum score multiplier for death penalties.
mp_nextmap | The next map that will load when the current one ends, unless ended by a trigger_changelevel. Displayed in the scoreboard.
mp_objectboost | Enables classic func_pushable physics (which is horribly broken, but fun). The higher your FPS, the faster you can boost pushables. You also get boosted.
mp_perf | Enables performance logging.
mp_prefer_server_maxspeed | If a map CFG configures a default maxsped value (`270` for Sven Co-op or `320` for Half-Life), then use the server's configured `sv_maxspeed` setting instead.
mp_rpg_laser_mode | Controls how laser dots guide rockets fired by NPCs and players.<br>0 = Rockets follow a random dot (HL behavior).<br>1 = Rockets follow the largest and most centered dot from the rocket's perspective (large = closer).<br>2 = Rockets follow the owner's dot only.
mp_score_mode | Controls scoring.<br>0 = Get points for damage. Suicide reduces score by 1.<br>1 = Get points for damage. Score multiplier is reduced after each death. Suicide does not reduce score by 1 (but you still get multiplier penalized).
mp_series_intermission | Control what happens when a game_end is triggered in a map series.<br>0 = Wait the usual amount of time for a game_end.<br>1 = Skip the waiting and load the next map immediately.<br>2 = Same as 1 but sends a message to all players informing which map is loading. trigger_changelevel will also show this message and bring up the scoreboard.
mp_sevenkewp_client_notice | Tell players where to download the SevenKewp client when they try to pickup a weapon that requires the custom client.
plugin_auto_update | if 1, automatically check for and apply plugin updates on map change.
plugin_update_path | Path to the pending plugin update folder. Plugins in this folder replace current plugins at the next auto update.
pluginlistfile | Name of the plugin list file (plugins.txt).
sv_colorcon | Colorize the server console.

## ReHLDS settings
Additional settings in [my ReHLDS fork](https://github.com/wootguy/rehlds).

Command | Description
--- | ---
sv_max_client_edicts | 1365 is the max entities a steam_legacy client can receive on join. If a new type of client is failing to connect due to an invalid index, then lowering this may help.
sv_lowercase | Set to 1 to lowercase all precached resources. Recommended for case-sensitive Linux FastDL servers. You should also lowercase all map files when enabling this.
sv_precache_bspmodels | The server can have more models precached than clients. By disabling BSP model precaching, the game dll can move server-side BSP models to the end of the precache list, thus allowing more models to precache client-side. Server-side models are used in entities like trigger_once, which are not networked to clients but are still needed server-side for collision detection.
sv_printcvar | Reduces log spam from CVars.<br>0 = Don't log any CVar info.<br>1 = Print only changes to CVars.<br>2 = Print changes and initial CVars every map load (HLDS behavior).
sv_retouch | Fixes bugs with monsters not being affected by things like trigger_push or trigger_hurt while not moving. Possibly causes other bugs. Set to 1 to enable.
sv_steam_auth | Set to 0 to disable steam authentication. New clients will get a fake Steam ID starting from STEAM_0:1:1000000000. This makes it easy to stress test with Xash3d. Without this you would need to run Steam in a sandbox for each test client.
sv_vis_test_limit | Limits the amount of tests that can run to determine if an entity is visible or not. Giant models sometimes need 10k+ tests which can greatly reduce server performance. A sane value is 4000-8000. Set back to 0 to restore model visibility while experimenting.