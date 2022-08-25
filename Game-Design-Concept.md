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

