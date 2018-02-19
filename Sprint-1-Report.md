# Sprint 1 Report

## Introduction
We are creating a game with the temporary title of ‘Battle Chess’. In the game, there will be two teams who each have a set number of units. The game will be a turn based strategy style game that takes place on a hex tile board. The flow of the game is as follows:

* Each person begins by placing their units wherever they want on their side of the map
* There are a number of unique units to be selected from, including the team leader. 
* Players attack each others units using various attack styles such as magic, ranged and melee attacks
* When the team leader is killed, the game is over and the opposing team is the victor. 

## Intended Progress

### Hex Tiles and Movement
Creating the board that the units would reside on. The board will be made of a double array of hexagon shaped tiles, meaning that there are six sides that a unit can approach a tile from. In addition to the hex tiles, the movement across these tiles will need to be implemented. Movement should be linear and units should have to move around tiles that are occupied rather than moving through them. 

### Main Menu
Create a main menu where the user will begin the game at. In the main menu we will have a ‘Start Game’ button, as well as a button for in game settings where certain things like audio levels can be adjusted.

### Texture and Animation
Add textures and basic animations to characters and spells. The animations should not be complex, but should imply that a movement of some kind is taking place. 

### Sound Design
Add basic in game music and sound effects for some spells and other in game actions. 

### Create Spells and Hotkeys
There will be numerous spells added to the game. Each spell will need its own models as well as its own animations to show when it is case. To make selecting an ability/spell easier, hotkeys will be added so that the user can take their turns more swiftly. 

### Character UI
Create a simple UI for each unit in the game, as well as the UI that the user will use to interact with their units. Examples of this would be a health bar, AP bar, spell selection etc. 

## Progress Reflection

The base game seems to be coming together. As a basic structure stands, if we need more character, they can be easily added in and react to each others actions. This can be done with just a drag and drop of a prefab character. We still need to make the game logic, but that is to come. We do have of a lot of errors using git with Unity. But we’ve been making them work as best as possible with some extra gitignore things.

## Problems Encountered

### Hex Tiles and Movement
Building the board was simple at first, as it started out as a board made of squares. Changing the tiles to hex tiles was a challenge, since now each tile has six points of entry instead of four. The implementation of Dijkstra's algorithm needed some heavy tweaking to allow for this, essentially when the graph of the board is generated, it needed to add two more neighbors to each tile, and it depended on whether the row was an even row or an odd one. Fixing it involved lots of trial and error, but eventually it came together really nice. 

### Texture and Animations
Getting animations to fire was fairly easy when only having one animation, the movement. But when it came to spells, it became more difficult. The spell effects are being triggered in a different script than movement. In order to get these to work, the character’s code had to go through a long chain of object scripts. It’s working now but needs to be reworked in order to have animations be in sync.

### Sound Design
Got an audio manager from Brackeys and got a loop of songs running for background and menu music. Also created sounds for all working spell animations.


### Create Spells and Hotkeys
Created an abilities manager that allows us to easily create spell effects such as dealing damage, healing, etc. Pressing a button or a hotkey will fire off a spell animation which can then apply different effects created using the abilities manager.

### Character UI
Created a simple UI that displays the characters health, ap, team, and whether they are selected or not. Also has a spell casting and movement indicator so you know when you have an ability selected.


## Projected Progress

### Using AP and Changing Turns
This issue turned into more of a sprint 2 objective due to its dependency on some sprint 1 deliverables. In sprint 2, we will implement the functions created in order to switch game control from one team(player) to another. We would also like to implement a function that switches the controlled unit if it doesn’t have enough AP to make a move, or if a player chooses to “pass” the unit’s turn.

### Class Archetypes
The class archetype is an important concept for our game. This will allow a player to distinguish their leader(king) from a lowly soldier(pawn). This will include different ability types and effects for each unit, giving each archetype its own, unique feel and allowing for more strategic gameplay.

### Simple AI
Since we want the game to be played single-player if wanted, we need to implement a simple AI to play against. For sprint 2, this will be a very simple AI. It will move towards the opponent when it can and attack when close enough to an enemy.

### Two-Player Game
We want this to have an option to play multiplayer where you can face another human person rather than the computer’s AI. This will most likely be done over LAN but possibly over the internet if we get the LAN working.

## Burndown Report

![Burndown Report](https://i.imgur.com/G0Y6Zrk.png)

Our burndown report is misleading because we had all of our completed tasks in the ‘Done’ pipeline rather than the ‘Closed’ one. This makes it look like we finished all of our issues the night before, however in reality we had most of this all completed the week before sprint 1 concluded. 

## Conclusion

We seem to be for the most part on track, there were a few things we didn’t quite get done in sprint1 but those will most likely get flushed out as we implement multiplayer in sprint 2. With sprint 3 being dedicated to polishing the game we feel confident we can get it done.


## Google Doc
https://docs.google.com/document/d/1nW1I7B33dER4p8_kIebc3-QMnIPR1u4mimKFqxVTH80/edit