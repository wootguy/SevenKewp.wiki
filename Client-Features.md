The custom client is based on the HL25 SDK. It does not run with the steam_legacy engine.

# Command Reference
CVar | Description
--- | ---
+commandmenu | Open the command menu. An easier way to use most of the commands listed here. Special options for updating and restarting the client are here.
+thirdperson | Toggle thirdperson camera. Bind this to a key and hold it down to rotate the camera with the mouse and zoom in/out by scrolling. If you type `+thirdperson` in console then type `firstperson` to disable it, not `+thirdperson` again.
cl_nametags | Controls player name tag display.<br>0 = Disable<br>1 = Enable<br>2 = X-Ray mode (tags shown through walls with a distance)
cl_nametags_hp | Controls name tag health display.<br>0 = Disable<br>1 = Enable<br>2 = Show only HP without name
cl_rspeeds | Set to 1 to show rendering stats (wpoly/epoly).
hud_centerid | Centers target info text. Higher numbers move it lower, negative numbers move it higher. 0 moves it to the bottom left of the screen.
hud_crosshair_mode | Sets crosshair display mode.<br>0 = HL default<br>1 = Dynamic<br>2 = Dynamic + show for weapons that don't normally have a crosshair (crowbar, tripmine, ...).
hud_crosshair_length | Length of the crosshair lines.
hud_crosshair_width | Thickness of the crosshair lines.<br>-1 = Set automatically by screen size.
hud_crosshair_border | Thickness of the crosshair border.<br>0 = Disable border.
hud_saytext_lines | Set max lines of chat history.
impulse 222 | Use a weapon's tertiary attack (dual uzi)

# New Features
Note: Many of these features are enabled only in Half-Life Co-op servers.

## For Players
- **MORE GUNZ**:
  - Sniper rifle (from Opposing force)
  - M249 (from Opposing force)
  - Desert Eagle (from Opposing force)
  - Minigun (from Sven Co-op)
  - Dual Uzis (from Sven Co-op)
    - Tertiary fire toggles dual uzi mode, if 2 uzis are held.
  - `impulse 222` triggers a weapon's tertiary attack.
  - 6 weapon slots.
- Lagless RPG laser and Egon flare.
- Reworked thirdperson camera using `+thirdperson`:
  - Allowed in Co-op servers. Disallowed in HLDM servers (no cheating...)
  - Hold your `+thirdperson` button to rotate the camera with the mouse and zoom in/out with the scroll wheel.
- Reworked chat:
  - History shown while typing a message.
  - `hud_saytext_lines` CVar - Controls how many chat messages can be shown at once (5 in HL. 10 recommend.).
  - `hud_saytext_time` behavior changed. It controls individual message display time, not history scroll time.
  - Chat grows from bottom to top.
  - Chat input appears under the chat, not at the top of the screen.
  - Chat messages appear in the console instantly, not when they disappear.
- New scoreboard elements:
  - Current map
  - Next map
  - Time left in current map
  - Status of each player
  - Colorized ping
- OpenGL Fog (disabled in Software mode for performance). Toggled with `gl_fog`
- Client update checker and installer.
  - Uses Curl to query and download from the release page of this repository.
    - https://api.github.com/repos/wootguy/SevenKewp/releases/latest
  - A HUD message is displayed when your client version does not match the server. Many features are disabled when this is displayed.
- New custom command menu options (`+commandmenu`):
  - `!UPDATECLIENT` - Updates your client, restarts the game, and reconnects to the server.
  - `!REBOOT` - Restarts the game and reconnects to the server.
- `hud_centerid` centers _both_ lines of the status bar.
- Mouse is not moved to middle of the screen during level changes (multitasking annoyance).
- `-nsfo` launch option - Disables fullscreen optimizations in Windows when using a borderless fullscreen window.
  - This fixes Windows screenshots, and fixes screen flicker and lag during alt-tab.
- `cl_rspeeds` Cvar - displays `r_speeds 1` statistics as a HUD element instead of as console spam.
  - Expect low FPS in either of these scenarios:
    - 2000+ wpoly = poorly optimized map.
    - 100,000+ epoly = poorly optimized player models, or too many models in general.
- `slot1`-`slot10` are automatically bound to number keys 1-0 so that new weapon slots and large text menus work.
- Added name tags with health display (controlled with `cl_nametags` and `cl_nametags_hp`)
  - Set `cl_nametags` to 2 to display tags through walls with a distance to each player.
  - `cl_name_tags_hp` 0 = Disable. 1 = Enable. 2 = Display HP without name.
- Dynamic crosshairs that display the real accuracy of each weapon.
  - `hud_crosshair_mode` 0 = HL crosshairs, 1 = Dynamic crosshairs, 2 = Dynamic + enable for weapons that don't normally have crosshairs.  
  - `hud_crosshair_length`  Length of the crosshair lines.
  - `hud_crosshair_width` Thickness of the crosshair lines. -1 = Set automatically according to screen resolution.
  - `hud_crosshair_border` Thickness of the outline. 0 = Disable.

## For mappers and coders
- Weapon limits increased:
  - 5 -> 6 weapon slots
  - 5 -> 8 weapons per slot
  - 32 -> 64 max weapons
  - 127 -> 999 max clip size
  - 255 -> 999 max ammo
- Generic custom weapon prediction system allows servers to make new hitscan weapons without a client update (documentation coming with the v1.0.0 release).

# Fixes
- Mouse trapped inside a rectangle with m_rawinput 1 (3f6e2ae3c86e0d0fa2bbc9ccd355f3a35195082b)
- Ammo history slot not reset (c6ff80c <- FWGS#460)
- Mp5/Glock reloading twice when holding the reload key (aa62b90)
- Egon flare not displayed in HLDM (57a02e6)
- Weapon deploy animations not playing with `lastinv`
- Integer overflow in team scores (32767 + 1 = -32768).
- Crash leaving the game while your chat sound is playing.