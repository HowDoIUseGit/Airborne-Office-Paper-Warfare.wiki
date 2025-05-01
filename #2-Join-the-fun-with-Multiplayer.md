# Development Blog: Week 2 – Multiplayer, Shooting Overhaul, and Minimap Beginnings

Welcome back to our second development blog! After laying the groundwork for our paper plane combat game last week, we dove into some major features that will shape the gameplay experience. This week, we focused on introducing multiplayer functionality, refining our shooting mechanics, and beginning work on a minimap for better situational awareness.

# Time used this week
- Alex:
- Felix: 12h
- Len: 6h
- Margot: 0h
- Simon: 7h


# Multiplayer Implementation

One of the biggest steps forward this week was the addition of multiplayer. Players can now create a lobby that others can join, making real-time aerial battles possible! This required a lot of behind-the-scenes work to ensure seamless connection handling, synchronization between players, and a smooth experience overall.

![image](https://github.com/user-attachments/assets/8d98355b-c65f-48d4-abe4-dfd6f4f41c18)


At the moment, our lobby system is still in its early stages, but it allows players to host and join matches with ease. Over the coming weeks, we’ll be focusing on improving stability and reducing latency issues.

# Bullet Shooting Overhaul

After testing our initial shooting mechanic, we realized it needed an overhaul. The new bullet script is now suited for multiplayer purposes. The playable planes also got a hitbox which is based on their mesh. Because of the distinct shape of paper planes a mesh collider was used in sted of the usual box or capsule colliders. While this allows for better suited hitboxes it also takes more processing power aswell as makes the calculation for different damage areas harder. We chose this approach to reduce the sorrow for the players if they think they shouldn't get hit by a projectile because the model isn't hit but the hitbox is bigger than that. We might need to reiterate this decision in the future if we are in the need for more processing power.
This new approach needs some testing now. Before that we want to create first weapon and projectile assets to make the testing more fun.

# Minimap Development Begins

To help players navigate the chaotic airspace, we started implementing a minimap. The goal is to provide an easy-to-read overview of the battlefield, showing the player’s location along with nearby enemies. While still in its early stages, this feature will be essential in helping players strategize and locate opponents in fast-paced multiplayer matches.

In the coming weeks, we’ll refine the minimap’s visuals and functionality, ensuring it integrates smoothly with the rest of the game’s UI.

![image](https://github.com/user-attachments/assets/81779d85-4d69-47f5-9b89-75e1746c4811)

# What’s Next?

With multiplayer now in place, our next steps will be:

- Improving networking performance and reducing lag

- Creating the map

- Expanding the weapon arsenal with new office-themed projectiles

- Finalizing the minimap and refining UI elements

- Testing and balancing multiplayer dogfights to ensure engaging gameplay

We’re excited about the progress we’ve made and can’t wait to keep improving the game! Stay tuned for next week’s updates, and as always, happy flying!
