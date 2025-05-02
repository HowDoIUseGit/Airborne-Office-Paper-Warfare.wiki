# Addictive Patterns
For the addictive patterns we had a lot of ideas which we could implement. Unfortunately given the time constraints we had to limit the ones we actually implement.

## Planned ideas

- Achievements
- Gambling (Lootboxes or something similar)
- Player statistics after each round
- Single/Multiplayer
- different playable paperplanes

## Implemented ideas and connected patterns

- Gambling: We introduced a kind of loot box in our update last week. These boxes can be found over the whole map and give you a random weapon. As of now we only have two different kinds of weapons but as you will see later in this weeks post adding more weapons is pretty simple with the right architecture for it. The loot box aspect can be seen as part of the explore pattern. With it you can explore the different kinds of weapons during one match. On the other hand it also brings fresh experiences with each match because of the unpredictable loot. Also with the introduction of limited ammunition the players need to use that feature.

- Different Models: We have prepared some different models in the editor but since we lost our member in charge of models during the semester we only have one finished model which is playable. Changing the texture of the plane is easy enough tho to provide something for the express pattern.

- Player statistics: Player statistics are also prepared and data is collected in the background. To see this data a scoreboard would be needed but for that only the UI elements are missing. So we also have something for people who want to compete with each other.

# Architecture
## General architecture

We followed the single responsibility principle with splitting every function we want to have in a different script and structured these with folders to get a better overview.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/folderStructure.jpg)

![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/folderStructure2.jpg)

For that it is also important to mention that also every UI element needs its own script to ensure the right behavior. When we did the HP bars we had to have one script for the hp bar handling, another one for the UI element and the script which handles the health. We put the player's health into a script called player stats. In the end all the scripts become part of the player prefab. Inside this prefab we used several GameObjects to further structure the different functions.

## Fabric pattern

For the weapons we used the fabric programming pattern. Unity supports this itself with scriptable objects. They work like blueprints which can be used to create game objects. 
In this picture you can see that we used an abstract class to focus the shared functionality in one class. With the line > [CreateAssetMenu(menuName = "Weapons/PencilShooter")]

![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/Fabrik.jpg)

you can add this blueprint to the menu dialog for creating something new. There you can easily create multiple instances of this blueprint with different stats.

![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/MenuForWeaponEditor.jpg)

# Lessons learnt

