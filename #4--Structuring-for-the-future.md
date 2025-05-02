# Development Blog: Week 4 - Structuring for the future 

some intro

Here’s a breakdown of what’s new:

# Time used this week
- Alex: 
- Felix: 4h
- Len: 2h
- Margot: 1h
- Simon: 3.5h


# UI

This week, we’ve given our Title Screen and Loading Screen a fresh new look! We’ve updated the UI with new background artwork that better aligns with our game’s theme and name, creating a more cohesive and immersive visual experience. Alongside the aesthetic upgrades, we’ve also made some important UX changes to streamline navigation. Previously, the Options and Exit buttons were specific to the Title Screen, but we’ve decided to shift to a new approach. Now, the Options button will be accessible from every scene, ensuring players can easily adjust settings no matter where they are in the game. This change not only simplifies the Title Screen but also improves overall usability, making it quicker and more intuitive for players to customize their experience.

## Minimap

We also addressed an issue with the minimap system where the player's plane was incorrectly rotating in 3D, causing it to appear side-on in the minimap view. Since minimaps should present a top-down perspective, this behavior was both visually confusing and incorrect. The issue has now been patched, and the plane's representation on the minimap remains locked to a flat, top-down view as intended.

# Playerstats and weapon handling

We combined the player stats into a new class. In this class not only is the maximum amount of ressources set but also the current amount tracked. For this we used a scriptable object. Additionally we introduced player settings which can now be set aswell. There will be a need to create a menu for this in the future. Also the damage event are currently handled in the projectile class. Whether this will continue to be our approach or not is currently investigated because if we want to introduce collision damage we might to create a damage receiver class. The current spawn area for projectiles is handled with an offset in the weaponscript class. 

# What’s Next?

Our next steps will be:

- Introducing the new designed weapons and ammunition to the game
- Completing the class diagram mentioned in last weeks update
- Designing and implementing the complete lobby and prelobby

We’re excited about the progress we’ve made and can’t wait to keep improving the game! Stay tuned for next week’s updates, and as always, happy flying!
