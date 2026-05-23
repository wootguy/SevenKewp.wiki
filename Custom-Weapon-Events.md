Events work similarly to animation events in weapon models. The difference is you have far more event types and trigger conditions available. There is a limit to how many events a weapon can have to keep network data small. Check the console for errors when picking up the weapon.

Below is the syntax for an event section header:  

[ $\color{#00dd00}{event}$ . $\color{#ff0000}{condition}$ . $\color{#00ffff}{type}$]  
  
$\color{#00dd00}{event}$ = This section defines an event trigger. This is always "event".  
$\color{#ff0000}{condition}$ = The condition which triggers the event. See [Event Conditions](#event-conditions) for valid values.  
$\color{#00ffff}{type}$ = The type of event that will be triggered. See [Event Types](https://github.com/wootguy/SevenKewp/wiki/Custom-Weapon-Event-Types) for valid values.

Example:  
`[event.primary_clip_is_1.weapon_anim]`  
This event would play a weapon animation when the primary clip equals 1 after an attack.

# Event Conditions
Conditions describe when the event will trigger.

Condition | Description
--- | --- 
primary_attack<br>secondary_attack<br>tertiary_attack<br>primary_alt_attack | Trigger when an attack begins, unless the attack fails (underwater, no ammo).
priamry_clip_is_`X`<br>secondary_clip_is_`X` | Trigger when the clip is set to `X` after an attack. X = 0-31
primary_clip_is_odd<br>secondary_clip_is_odd | Trigger when the clip is an odd number after an attack.
primary_clip_is_even<br>secondary_clip_is_even | Trigger when the clip is an even number after an attack.
primary_clip_is_not_empty<br>secondary_clip_is_not_empty | Trigger when the clip is not 0 after an attack.
primary_attack_charge<br>secondary_attack_charge | Trigger when the attack begins charging. Delayed events are cancelled when charging stops or fails.
primary_attack_overcharge<br>secondary_attack_overcharge | Trigger when the attack is overcharged. Overcharge time is configured in `[primary_attack]` / `[secondary_attack]` ([link](https://github.com/wootguy/SevenKewp/wiki/Custom-Weapon-Attributes#charged-attacks)).
primary_attack_start<br>secondary_attack_start | Trigger once when an attack starts. Does not trigger again until the attack button is released and pressed again.
primary_attack_stop<br>secondary_attack_stop | Trigger when an attack finishes or fails.
primary_attack_fail<br>secondary_attack_fail | Trigger when the attack fails (underwater, no ammo).
reload | Trigger when a reload begins.
reload_empty | Trigger when a reload begins with an empty clip.
reload_not_empty | Trigger when a reload begins with a non-empty clip.
reload_finish | Trigger when a reload finishes.
deploy | Trigger when the weapon is deployed.
bullet_fired | Trigger after a bullet is fired. Can be used to ensure things like recoil events don't affect the bullet accuracy.
laser_on | Trigger when the laser is turned on.
laser_off | Trigger when the laser is turned off.
zoom_in | Trigger when activating the scope.
zoom_out | Trigger when deactivating the scope.
impact_primary_any<br>impact_secondary_any<br>impact_tertiary_any<br>impact_primary_alt_any | Trigger when a bullet/projectile/beam impacts anything. The event position is set to the point of impact.
impact_primary_world<br>impact_secondary_world<br>impact_tertiary_world<br>impact_primary_alt_world | Trigger when a bullet/projectile/beam impacts the world. The event position is set to the point of impact.
impact_primary_monster<br>impact_secondary_monster<br>impact_tertiary_monster<br>impact_primary_alt_monster | Trigger when a bullet/projectile/beam impacts a monster. The event position is set to the point of impact.

# Event Delay
All events share this attribute. It won't be included in the event type tables. Think of it as an extended definition of the event condition.

Attribute | Type | Default | Description
--- | --- | --- | ---
delay | time | 0ms | Time to wait before triggering the event.