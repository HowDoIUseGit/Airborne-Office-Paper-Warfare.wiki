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

# Player Feedback

After weeks of development, tweaking mechanics, and fine-tuning visuals, we concluded that if we want to know, how our player base perceive our game, we should ask them. There’s nothing quite like watching someone experience one creation for the first time. That's why we created a small form for our test players, so that they can share their opinions. Those insights give us the opportunity to steer the development in the correct direction by focussing on what our players want or need instead of what we think our players want or need.

Starting with the generell opinion, none of our test players disliked our game, however there are 25% of players which we still have to convince.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/Screenshot%202025-05-02%20155201.png)

Choosing the correct graphic style is crucial because it sets the visual tone of the entire game and directly influences how players emotionally connect with the experience. A well-matched art style enhances immersion, supports the narrative, and helps communicate gameplay mechanics more intuitively. Whether aiming for realism, minimalism, or something stylized and abstract, the chosen aesthetic shapes expectations and can even define the target audience. An inconsistent or ill-fitting visual style, on the other hand, can create confusion, break immersion, or make the game feel unpolished—regardless of how strong the underlying mechanics are. For our game, we decided to go with a low-poly, more simple art style which is often used for smaller party games like our game is trying to become. Based on the player feedback we made the right choice with that. None of our contestants disliked the art style we used, even if it wasn't an art style, they personally would use or would have chosen to create their own game.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/Screenshot%202025-05-02%20155207.png)

Receiving player feedback on how difficult the game is, is essential because it helps to ensure that the our game matches the intended experience. Difficulty that is too high can frustrate and alienate players, while a game that is too easy may fail to engage or feel rewarding. The feedback we received reveals that our players still struggle and we have to do some adjustments. Even tho our game doesn't have a literal difficulty (e.g. easy, normal, hard), our implemented mechanics like how to maneuver the plane, how fast and big the planes are or how open-spaced the map was design, all influence how our players perceive the difficulty of our game.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/Screenshot%202025-05-02%20155214.png)

A successful game is determined by its player base. So thats why we concluded, that if we want our players to have fun, we should ask them, what they may think is still missing in our game. From new game mechanics or meta shifting content like adding health packs or new weapons to fun increasing features like a voice chat or skins for the plane, our test players came up with great ideas that we can now look further into. But also getting no new ideas as feedback still is very valueable to us, since it shows that there are players who are happy with what we come up and provide.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/Screenshot%202025-05-02%20155222.png)

Last but not least, a buggy game often brings less joy. However the more one is working on a game, the more one oversees, which is why we depent heavily on our players to report any experienced bugs, so we can fix them. The bugs we get send also determine the necessary order in which we should start fixing them. Since 3 out of 4 reported bugs are the same, that bug will be the first one we will tackle.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/Screenshot%202025-05-02%20155227.png)

# Conslusion based on Game Analytics

We have implemented some Game analytics into our game because they provide objective data on how players interact with a game, revealing patterns that aren’t always visible through observation or feedback alone. By tracking metrics like session length, deaths by crashing into objects, or tracking the strength of each weapon by comparing the kills they were used to, we as developers can identify pain points, optimize gameplay balance, and make informed decisions about future updates.
As seen as in former weekly blog posts, we implemented some game analytics that mostly track data for us, that will help us to adjust the overall games difficulty and performance.

A long loading game is a bad game. No one wants to wait multiple minutes until one can start playing the game. But looking at our own statistics we did manage to do quite a good job by having a median loading time of around 2 seconds. Depending on what kind of system the user has - based on the ones who already have played our game - our loading time differs from around 1.2s up to 4.4s. Keeping an eye on the amount of people who have to wait the longest is cruial since they can indicate a bad performance of our game.
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/loadingTime.png)

Our statistics also can/do align with our player feedback which can be very helpful to faster determine bad game play decisions. In our case, among other things we track how many shots have been fired as well as how many of them have hit someone. Seeing that out of all shots not a single one has hitted a player we can conclude, that we have to do some adjustments on the base game mechanics. Tweeking them should result into our players being able to hit others. 
![](https://github.com/HowDoIUseGit/Airborne-Office-Paper-Warfare/blob/main/Blog/shotsShot.png)

But also having no data at all can be very helpful if interpreted correctly. Even tho we track how many kills a player does as well as how many kills where done by what kind of weapon, having no data of that at all supports what we already have concluded in the upper paragraphs.

# Lessons learnt

* multiplayer games are by far more complex than a singeplayer game
* deviding the game into smaller independent parts makes it easier to code
* to build an successful game you have to believe into what you are making and you should do it because you find joy by doing so
* learning how to structure the game code before starting to acutally code is important to have a cleaner, easier to use code base
* having people to test the game/game features who have nothing to do with the project helps to find bugs, therefore that should be done very early in the development until the project is finished
* designing is a pain in the ass, find someone to do it for you if you dont enjoy it doing it yourself

# Time spend for the project

* Alex: 28.5h
* Len: 32.5h
* Margot: 30.5h
* Felix: 48.5h
* Simon: 50h