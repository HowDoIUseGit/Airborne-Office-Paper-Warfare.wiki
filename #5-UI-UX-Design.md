# Development Blog: Week 5 – UI/UX design

This week, we’ve again made significant progress on a variety of different topcis. On the one hand, we had a huge growth in our overall design.
Here’s a breakdown of what’s new:

# Time used this week
- Alex: 
- Felix: 12h
- Len: 6h
- Margot: 5h
- Simon: 19.75h


# UI/UX

## Lobby

First impressions matter, and the lobby is often the first thing users see when they enter our platform. The old design was functional but needed a visual upgrade. This is the reason why we reworked the design and tried to match it with our new loading and title screen design from last week. To match it, we did the following:

- Updated the color scheme and typography for a cleaner, more game fitting aesthetic.
- Improved spacing and layout to reduce clutter and make navigation more intuitive.
- Added more options to find or create more specific lobbies.

![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/_prelobby_01.png)
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/_prelobby_02.png)
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/_prelobby_03.png)

## 🛠️ Pre-Lobby Redesign

The ingame lobby has also received a complete design overhaul.  
Not only is the visual experience much cleaner now, but functionality has also improved significantly:  
**All players currently in the lobby are now displayed in real-time.** So you will know weather all your friend are in your lobby and you can start the game or not. You are playing with randoms? No Problem! the player counter will tell you if your lobby is full or if you can wait for more people to join your room.
This allows for better coordination and feedback before starting a match.

## 🗺️ Minimap Visual Improvements
The minimap received a visual overhaul to better fit the game's aesthetic and improve clarity during gameplay.
We refined its look to make it more cohesive with the rest of the UI and added polish to its appearance.
In addition, we worked on smoothing out its behavior and responsiveness, making it more fluid when tracking player positions and movements. This should offer a more seamless and readable experience mid-game, especially in fast-paced moments.

![Frame](https://github.com/user-attachments/assets/20f59b79-e695-4318-b5a7-5d8c9cf55479)

## 🌐 Global Options – Player Names

Players are now automatically assigned a default player name (Pilot#xxxx) when starting the game.  
More importantly, **players can now change their nickname at any time** via the global options. But please keep in mind that your changes to your name only apply for rooms you joined after changing your name!  
This name is used across the game and is visible to others in lobbies.

## 🐞 Bug Fixes

### ✅ TabChanger Glance/Filter Button

The `TabChanger` component previously failed to switch correctly when using the Glance/Filter buttons.  
This issue is now resolved – buttons work as intended, and players can switch views without issue.

### ✅ Room Creation Issue

Previously, players could only create a single room per session.  
After leaving the first created room, the game required a restart to create another one.  
**This bug has been fixed!** Players can now create and leave as many rooms as they like in one session without any problems.

## Introduction of HP Bars

We started introducing player stats and as a first asset introduce health bars for all players. For yourself you can find your HP bar on the bottom left while the HP bars of the other players will zoom with them. The bars will automatically update if the value is changed. In futuer updates we intend to also introduce stats as left ammunition. Stay tuned for the next updates.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/HP_Bar_enemy.jpg)

# Weapon system

With dummy weapons working we did a new overhaul and introduced a new weapon system which makes developing new weapons with different functions easier. For now we have normal projectile weapons in paper shooters and a homing weapon with the pencil shooter. Pictures will follow once we have the assets ready. Also while each weapon has its own projectiles they are not fixed on this specific projectile so we may introduce different ammunition for the same weapon.

## Weapon Swapping
We created a small weapon swapping system as first method to personalize your playstyle. In the future we want to introduce a customization menu where you can edit your own plane to suit your taste.

![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/WeaponSwap1.jpg)
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/WeaponSwap2.jpg)

# What’s Next?

Our next steps will be:

- Applying the assets to the weapons
- Introduce more stats to the player
- Start collecting data on how you enjoy the game to develop further

We’re excited about the progress we’ve made and can’t wait to keep improving the game! Stay tuned for next week’s updates, and as always, happy flying!
