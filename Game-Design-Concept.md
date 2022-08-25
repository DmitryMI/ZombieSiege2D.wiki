# Zombie Siege 2D - SFML-based game for Windows

## 1. General Information

This game gives a player a chance to feel the fear and the horror of being lost in the woods during a Zombie Apocalypse!  They are approaching from everywhere! You have no weapons and no shelter. The only way to survive – chop the trees and build your way to existence in this cursed world…

The game is a top-view RTS with elements of building simulator and survivor-horror. The player controls a set of survivors, which are capable of chopping trees, building structures and fighting. The gameplay consists of gathering resources out of the game map, using them to build some fortifications and fighting approaching waves of zombies. 

Concept of a player's game view:

![Concept of a player's game view](https://user-images.githubusercontent.com/29873978/186781119-554b9c81-fea0-4ab2-9f7a-4fe94b6383cd.png)

The player does not have a direct control of the survivors. Instead, player gives indirect orders (e.g., “chop N units of wood”, “build a tower here”) and the game finds the most suitable survivor for each order. This way the game is easy for unskilled players, and can be ported to touch-screen-controlled devices.

The game is endless, there is no victory. The task is to survive as long as possible. The game ends when the player has no survivors left. It will be possible to get new survivors during the gameplay by some means (e.g., welcoming randomly occurring refugees).

The graphics consist of a mix of isometric and “flat” sprites. This choice makes the graphics development simple and in the same time very attractive to potential players. Sprite-based games are still very popular, especially among indie-developers. Good to note that simple graphics allows a small team to focus on the gameplay and make it more exciting.

## 2. Detailed Game Description

Basic concept – endless RTS with elements of building management and tower defense. 

Back story – a group of survivors are lost in the woods while being chased by a hungry horde of zombies. They have some time to build up defense and prolong their suffering for at least a couple of days.

Game objective – gather wood, build structures from a pre-defined set, kill approaching zombies. Survive as long as possible.

### Gameplay

After game starts, there is the main menu screen. It offers to start a new game or load a saved game from disk, change graphics, audio and keyboard settings and to exit.

After pressing New Game, a random map is generated. The player needs to wait until the generation is finished. After that, player sees a group of his survivors standing still with no pre-built structures or resources. At this point the player can start giving orders. The first order should be “chop wood”. The survivors will start gathering wood. The chopped wood simply adds to the player’s wood counter.

After getting some minimal amount of wood, the player can start building first houses for the survivors. Each house can fit up to N humans. 

The building process looks like this: 
1. Player selects a desired building from a UI list
2. Player selects a desired location using the mouse or the touchscreen (with some limitations, e.g., cannot build on top of other structures)
3. The game selects the most suitable survivor for this task and instructs them to build
4. This survivor becomes busy for some time building the structure
5. After some time passes, the building is ready for use, the survivor is not busy any more

The zombies start their attack after some time passes (e.g., 2 minutes after the game start). The attacks will repeat infinitely with some random periods (e.g., every 3 minutes). When the zombie attack starts, Zombies are spawned at the map edge.

Zombie AI is simple – the zombie approaches the closest survivor and tries to hit them. After some hits, the survivor dies and becomes a zombie. For additional info on zombie AI, please, see Section 3: Technical details, Notes on Zombie AI.

The GUI should show these elements:
1. Available building options and building-order buttons. Can be two-in-one.
2. Current amount of wood
3. Current amount of survivors
4. Mini-map

Planned GUI scratch:

![Planned GUI scratch](https://user-images.githubusercontent.com/29873978/186781601-4c7ed6fd-3892-431c-b2bd-95db8b30d5d7.png)

The heart of the game is economy management and good building strategy. Since all direct actions are performed by the survivors’ AI, the game does not depend on the player’s reaction or speed. 

The game is not intended to be multi-player.

The difficulty of game is varying. The more time the player survives, the more zombies will spawn on each attack.

## 3. Other aspects

### Characters
The survivors are not unique; therefore, they have no names or personal characteristics. However, it is possible in the future to implement different types of survivors, e.g.: basic (worker), archer, swordman, rifleman, etc. The approach can be like that: all survivors start as workers and can be upgraded by the player to some advanced role.

### World

The world is a randomly-generated forest with a fixed boundary. In future it is possible also to implement rivers, lakes, rocks, etc.

### Controls
The game heavily relies on touchscreen or mouse. The keyboard can be used for quick building using hotkeys (e.g., Build House is Key 1, Build Wall is Key 2). 

On the screen there are only some clickable buttons: building orders. I suggest there to be one button per building. Player also can click on a tree to make the survivors to chop it. Since the trees are obstacles, the player can use them as part of defense system, therefore the selection for chopping must be manual.
The player can move the camera around the world using a middle mouse button and mouse drag, WASD keys, or via clicking the mini-map.

Also, there should be a Esc-menu, that offers the user to save a game, load another saved game or to exit.

### Graphics

The Graphics heavily rely on pixel-art sprites and are completely 2D. The style should look like medieval or “makeshift”, despite the game is not settled in the past. This style selection highlights that everything is created by the survivors, who lack instruments and skills.

Structure example. Note the simplicity of the building: it is definitely created by some unskilled villager

![Structure example. Note the simplicity of the building: it is definitely created by some unskilled villager.](https://user-images.githubusercontent.com/29873978/186781773-8d87d88f-2ac9-457c-8a89-aee869dd5fb5.png)

Source: [https://opengameart.org/content/gnomish-buildings](https://opengameart.org/content/gnomish-buildings)

Survivor sprite example. Note that it is easy for an artist to draw exchangeable clothes or armor for them:

![изображение](https://user-images.githubusercontent.com/29873978/186781832-033aeb16-1f1c-4c0f-aa6b-a6df4add836e.png)

Source: [https://opengameart.org/content/4-direction-isometric-human-male-standing-walk-attack](https://opengameart.org/content/4-direction-isometric-human-male-standing-walk-attack)

Sounds
The game will be based on simple 8-bit-like sounds. 
The major sounds are: 
1. Chopping sound
2. Grass foot steps
3. Zombie roar 
4. Hit sounds (on flesh, on wood)

The suggested approach is to used Creative Commons sound libraries.

The music is not so important; however, I see it as a good addition to the game sound. I would prefer some scary and slow music for “times of peace” and very energetic and terrifying music for zombie attacks.

## 4. Technical details

### Notes on Zombie AI

The game should prevent a situation when all zombies are attacking a single survivor, because it is inefficient and boring for the player.

Zombies are a bit faster than a survivor, which forces the player to build, not to run away. Actually, the player has no means to move the survivors manually, because the game moves them. Therefore, the run-away strategy is completely impossible.

If the zombie sees no survivors in the open, they start to hit the occupies structures: e.g., archer-towers or houses. If even this is impossible (e.g., zombie cannot find a path to any target), then the zombie starts hitting the closest unoccupied structure. The game should prevent usage of “maze-strategy”. Player should be not able to build a complicated maze, where the pathfinding algorithms gets stuck and the zombies die delivering zero damage to the player. One approach is: if the shortest path to the target is much longer, then the distance to the target, the zombie selects to hit the closest obstacle and not to walk along the path.

Example of a maze. The target with a long-range weapon is OP, because a stupid zombie will die before inflicting any damage. Instead, a clever zombie must break the walls:

![Example of a maze](https://user-images.githubusercontent.com/29873978/186781951-17c13036-cc4f-4b00-8b6e-133ad2fc583d.png)

### Notes on Survivor AI
Since the survivors are not controlled directly, they will stand still if the player gives no orders. This behavior is bad, because it is unrealistic. Humans often do wander around. One of possible solutions is a wandering-mode of the Survivor AI. If there is nothing to do, the survivor will wander around their spawn location or around their last order’s target location. This is also not very convenient: what if the player wants to move the camp to a different place? This can be solved using houses. Each survivor can (or must) be assigned to a house. The survivor will wander around it if they have no orders. To move the camp, the player simply builds new houses and reassigns them to the survivors. 

We also should take into account the zombie-siege scenario. Survivors can hide in their assigned houses if they see a zombie.  






