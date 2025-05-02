# Development Blog: Week 6 – Game Analytics, Bugfixes and Gameplay/Visual Updates

This week, we’ve again made significant progress on a variety of different topcis. Here’s a breakdown of what’s new:

# Time used this week
- Alex: 
- Felix: 10h
- Len: 10h
- Margot: 19.5h
- Simon: 8.75h

# Options
We have now finally added a way to quit either a room or the game via our options menu. no need to alt+f4 anymore

# Time based rounds
A simple yet impactful addition that limits each game round to a specific duration. This was a design decision rooted in both gameplay balance and pacing. The goal was to give our players boundaries and to have an propper end, so that our players arent stuck in a gaming session for infinity. If the time is up, all players get send back to the room where they can start a new round

# Hitbox Fix
Hitboxes for players and projectiles are now fixed. While we use our Model of the plane for it's collider the bullets use a capsule collider. For this to happen there were some challenges to allow the collisions of players and projectiles to happen.

# Player Statistics
Player Statistics are now tracked. With that it's possible to see how many kills and deaths a player had.

# Respawn System
After the player's death you are now respawned after 3 seconds. Additional changes might occur to that in the future.

# Game Analytics

As part of improving game development workflows and gathering insights into player experience, we recently integrated Unity's Game Analytics service into our project. One of the first custom events we implemented is **game loading time tracking**.

## 🎯 Why Track Loading Time?

Loading time directly affects how players perceive your game. Long delays can lead to frustration, early exits, or negative reviews. Measuring how long your game takes to load can help us:

- Detect performance regressions early.  
- Identify optimization opportunities.  
- Analyze differences between devices or build configurations.  

## 🔫 Weapon and Player Game Analytics

We're now going further by tracking in-game behavior more comprehensively. This provides valuable data for balancing, debugging, and understanding how players interact with the core mechanics. Here’s what we’re tracking now:

- **All shots fired**, across all weapons.  
- **All shots that hit a player**, giving us hit accuracy data.  
- **Shots per weapon**, to analyze weapon popularity and usage.  
- **Kills and deaths per player**, helping us evaluate player performance and identify imbalances.  

These additions allow us to explore questions like:
- Which weapons are underused?
- How accurate are players on average?
- Are certain weapons or maps skewing the kill/death ratios?

# 🚀 Player Prefab Changes

- **Explosion Particles on Death**  
  Players now explode into particles upon death. These particles automatically despawn after 3 seconds (not parented, since the player is destroyed).
  
- **Camera Follow Overhaul**  
  We've added a *DelayedCameraFollow* script to the main camera, giving it a more dynamic trailing effect. The camera is now a child of the player prefab for a smoother follow experience.

- **Refined Flight Feel**  
  Tweaked movement parameters to improve the flight dynamics — smoother, more responsive, and just more *fun*.

- **Hit Cooldown Mechanic**  
  Players now have a 1-second cooldown after taking damage, giving a better sense of impact and momentary vulnerability.

- **Fisheye Camera Effect**  
  The camera now has a fisheye lens effect to give players a broader field of view — ideal for tracking fast aerial action.

# 🌍 Scene-Wide Updates

- **Full 1080p Support**  
  All scenes are now properly scaled to support 1080p resolution using "Scale With Screen Size".

- **Responsive Backgrounds**  
  Background images now scale with the canvas size to ensure a seamless visual experience.

- **Map Scale Increased**  
  All maps have been scaled 5x larger to give more freedom and room to fly.

# 🗺️ Map Adjustments

- **Lowered Walls**  
  We've reduced wall height for better visibility and less interference with aerial gameplay.

- **Optimized for Flying**  
  Level geometry has been reworked to better support flight-based movement.

- **Whiteboxing for Boundaries**  
  Added new whiteboxes to prevent players from flying out of bounds.

# 🎯 Pickups - Weapons & Ammo

This week introduced a major gameplay update with the implementation of a new pickup system, allowing players to dynamically acquire new weapons and ammo refills mid-game. These pickups are not only functional but now feel like an integrated part of the game world, both mechanically and visually.

## 🔫 Weapon Pickups

Players can now fly through rotating rainbow cubes scattered throughout the map to **switch to a random new weapon**. These cubes:

- Disappear immediately when collected  
- Respawn after a short cooldown (10 seconds)  
- Are synchronized across the network using Photon  
- Always equip a **different** weapon than the one currently held  

![WeaponPickup](https://github.com/user-attachments/assets/7b504b7f-98db-4a03-b9ff-a2e8e1a019ac)

This mechanic keeps gameplay varied and encourages exploration of different weapon types.

## 💥 Ammo System

We’ve added **limited ammunition** for each weapon, with each weapon type having its own configurable `maxAmmo`. Ammo is tracked per weapon instance and is visually updated in the UI after every shot, weapon switch, or refill. This adds a layer of decision-making to the combat loop, as players must now manage their shots and seek out resupplies when running low.

## 💾 Ammo Refills

Ammo refill pickups have been introduced as a second pickup type. These:

- Fully restore ammo for the currently equipped weapon  
- Have their own unique **spawn points**  
- Appear as animated, glowing pickups (see below)  
- Use the same respawn system as weapon pickups

![AmmoPick](https://github.com/user-attachments/assets/edcce0d2-7950-4a06-801b-f7d9c209e345)


## 🧠 Smart Spawn Management

Each pickup spawn point is now individually tagged as either a **weapon** or **ammo** spawn. This allows the `GameManager` to:

- Spawn the correct pickup type at game start  
- Handle respawn logic per point without hardcoding prefab types  
- Scale flexibly as new pickup types (e.g. health, powerups) may be added  

These changes not only improve moment-to-moment gameplay with more variety and clarity, but also significantly enhance the **visual quality and intuitiveness** of item pickups in the game world.

# 🧨 HomingProjectile.cs & RapidProjectile.cs

- **Improved Collision Behavior**  
  Both pencils (homing) and paperballs (rapid) are now destroyed upon hitting an enemy (dealing damage) or any solid object like walls.


# 🧬 PlayerMovement.cs

- **Realistic Pitching**  
  Pitching is now done relative to a point just in front of the plane's nose — makes flying feel way more natural.

- **Collision Impact on Movement**  
  Colliding with objects temporarily reduces movement control for a short recovery period.


# 🛠️ PlayerStats.cs

- **Refined Damage & Collision Handling**  
  Now handles collision damage properly. Wall collision code has been discarded for now.

- **Death Effects & Camera Trigger**  
  On death, particle effects are released, and the *TriggerDeathCam()* function is called.



# 🎥 DelayedCameraFollow.cs

- **Player-Follow Logic**  
  Vertical movement of the camera follows 1:1, while horizontal movement lags slightly for a cinematic feel.

- **Death Handling**  
  When a player dies, the camera is detached and placed freely in the scene to prevent deletion with the player object.



# 🧍 SpawnPlayer.cs

- **Smart Spawn Points**  
  Players now spawn randomly at one of six predefined spawn points. If a spawn point was recently used, it will be avoided to prevent spawn kills.

# 🛠️ Recent Bug and UI Fixes

We’ve also addressed a couple of issues based on internal testing and feedback:

- add the lobby name into the ingame lobby to ensure everybody nows in which lobby they are in
- closing the settings menu wont result in the game closing itself
- Players receive now a small feedback if the chosen lobbyname is not valid
- small adjustments to the backround in some scenes to fit the screen size
- The bug, where a player was send to the titlescreen instead of the lobby when leaving a room has been resolved
- **Custom player names** can now be successfully set and displayed in-game.  
- **Room info UI** has been cleaned up—placeholder data (dummy rooms) has been removed, and room details now only appear after a room is actively selected.  

These changes lay the foundation for deeper insights into player behavior and pave the way for a more balanced, stable, and enjoyable gameplay experience.