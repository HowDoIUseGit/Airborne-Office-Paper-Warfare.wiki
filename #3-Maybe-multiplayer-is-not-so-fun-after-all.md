# Development Blog: Week 3 – Lobbys

This week, we’ve made significant progress on a variety of different topcis. We've started with refining the lobby system as well as tackeling the yet not so good looking UI.
Here’s a breakdown of what’s new:

# Time used this week
- Alex: 8h
- Felix: 3,5h
- Len: 4,5h
- Margot: 5h
- Simon: 5h


# Lobby system and Scenes

## Loading bar

To enhance the player experience during scene transitions, we’ve added a loading bar for the title screen. This visual indicator ensures players know the game is actively loading and provides a smoother transition into the main menu. No more staring at a blank screen wondering if the game is working! The loading bar dynamically updates based on the progress of the scene load, giving players a clear sense of how much longer they’ll need to wait.

## Titlescreen

Our Unity game now has a title screen. It sets the tone, and provides smooth navigation for starting the game, exiting the gamee or adjusting settings. Built with Unity’s UI Toolkit & Canvas System, it ensures a seamless transition into the game. More refinements coming soon—stay tuned!

## Titlescreen - working buttons

The title screen buttons are now fully functional! Players can navigate through the game starting from the titlescreen down to starting a new game, joining a lobby, or closing the game. This might seem like a small step, but it’s a crucial one for ensuring a polished and intuitive user experience.

## Lobby these, lobby that

We’ve implemented restrictions for lobby names to ensure they adhere to specific guidelines (no special characters, minimum/maximum length, etc.). However, we’ve identified an issue: there’s currently no user feedback when a lobby name is invalid. This can be frustrating for players who might not understand why their lobby name isn’t being accepted. We’re aware of this problem and plan to address it in the next update by adding clear error messages or visual cues to guide players.

The room list, which displays all available lobbies, has received some attention this week. Here’s what we’ve been working on:
- Displaying all currently available lobbys
- Automatic lobby List Refresh
Even tho both functions are not fully ready yet due to a bug, which only lets the players see available lobbies if they were in the lobby scene while the lobby was created, the base was already set this week.

## Minimap Improvements

Work continued on the minimap this week to ensure it functions correctly in multiplayer matches. The minimap should now properly track all players in a session, providing a more reliable overview of the battlefield. Additionally, some design improvements were made to enhance visibility and usability.

![Minimap in Scene](https://github.com/user-attachments/assets/c0136c3f-3cbb-4c5b-8b21-6c9319ece0f3)

A new feature was implemented: icons that are visible only on the minimap to help players better identify key locations and other players. However, there is still a small issue — these icons currently rotate with the player’s movement when they shouldn’t. Fixing this behavior is a priority for the next iteration.

## Planned Architecture

To ease the future development we created a first software architecture which you can see in the following picture. With future updates this might change and needs to account for more parts of the game. It's an unfinished version which will get finalized in the coming week. That version might still change in the future with more knowledge about the unity framework. With the next version changes of the folder structure of the unity project will also start to address the differences between the wanted architecture and the current state.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/Planned_Architecture.drawio.png)

## New Objects and PBR Textures 
Added some new Models the Plane and first Design for a fragged Plane
![Paperwarfare Objects 1](https://github.com/user-attachments/assets/f8b1379e-23b7-4445-a835-c2f3ab622c38)

Added a Plane with attached Paper Straws and Paper Balls
![Armed Plane 1](https://github.com/user-attachments/assets/e5ef85c7-6974-48ad-a5f4-1f81890c9677)
![Paperball](https://github.com/user-attachments/assets/1b5fd8df-483c-4f3d-baa7-9e0e59394586)

Created three PBR (Physically Based Rendering) Textures for future Models
![Metall](https://github.com/user-attachments/assets/886d7219-6bd8-4704-823c-7b63a178372e)
![Wood](https://github.com/user-attachments/assets/6b80ef4b-18ce-4fa0-8af3-402c16e69a54)
![Sand](https://github.com/user-attachments/assets/0b8a80e4-352d-405d-824d-c135a58def74)


## First map

Our first 3D map is ready! We've modeled an office environment with textures, bringing our game world to life. While it looks great, it currently has no collision and still needs whiteboxing for testing and optimization.

![MapScreenshot](https://github.com/user-attachments/assets/7d14e81d-addb-4ec4-9ffa-79805c2eee1d)

# What’s Next?

Our next steps will be:

- Improving networking performance and reducing lag

- Finalizing player lobbys

- Blueprint for the player general settings

- Adding lightning and collision to the map

We’re excited about the progress we’ve made and can’t wait to keep improving the game! Stay tuned for next week’s updates, and as always, happy flying!
