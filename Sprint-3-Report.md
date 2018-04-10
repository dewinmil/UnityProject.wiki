To see the report with all of the correct formatting and editing, click on this link:
[Sprint 3 Report](https://docs.google.com/document/d/17-NfL7ZcGq4Pdd4klGdOFHE-rMYShrwGjI4IUn7Oa64/edit)
# Sprint 3 Report

## Introduction
We are creating a game with the temporary title of ‘Battle Chess’. In the game, there will be two teams who each have a set of ten units. The game will be a turn based strategy style game that takes place on a hex tile board. The flow of the game is as follows:

Each person begins by spawning their units on their side of the map
There are a number of unique units to be selected from, including the team leader. 
Players attack each others units using various attack styles such as magic, ranged and melee attacks
When the team leader is killed, the game is over and the opposing team is the victor. 

## Intended Progress

### Using AP and Changing Turns
Both movement and ability uses use AP. When you change turns, you get some AP back. 

### Class Archetypes
We now have five unique character archetypes that have different abilities.

### Make the Game Winnable
You can now win the game by killing the other person’s leader. 

### Improve UI
The camera starts facing in different directions for the different players. Volume slider now has functionality. Units are deselected when the menu is brought up.

### Melee Combat
Characters now have a melee attack and not just ranged spells.

### Limit Spell Distances
The abilities and movement all have limits to them now. So you can only use certain spells in a certain distance. Each ability is different.

### Create/Implement AI
This was scrapped as being too ambitious to add when there were more core improvements and fixes to the game that were still needed.

### Highlight Tiles for Number of Moves
When selecting the move option on a character, the tiles around them will be highlighted based on how many moves they have left. 

### Highlight Tiles to Indicate Range of Spells
As we have limited the range of spells we thought it prudent to give the players an idea of just how far each spell could reach. The tiles around the character turn red to indicate the range at which they can cast an ability.


## Progress Reflection

Although it may not look like there was that much added to the game, there is. The actual game logic is in there now which actually gives us rules to the game. There were a lot of changes to give limits to spells. There were also a lot of bug fixes as we went. But all around, this sprint went well and a lot was accomplished.

## Problems Encountered

### Environment
The environment was a little bit of a pain to implement. When trying to get things to register the environment as being solid took awhile. You could walk through it and cast spells through it. So I made the tiles underneath the environment “unwalkable”. This made it so the characters would path around them. Then the environment themselves were tagged as “terrain” and the code was changed with the abilities that allowed to spells to collide with an object that was tagged with terrain.

### Tile Highlighting
Getting tiles to highlight around the selected unit based on their number of moves remaining seemed trivial. The initial idea was to just highlight tiles surrounding the unit until we reach N moves from the unit, making this a dynamic solution meaning we could use any number of moves. However, many issues came as this was implemented. There were so many variables to take into account that it quickly got out of control. Variables such as is the number of moves on the unit odd or even, is the unit standing on an odd or even row, and what section of the board they are on. After much trial and error, a fairly efficient and straightforward algorithm was created that works great. 

### Camera
The main camera was not able to tell which player was the server and which the client, so this made it difficult to change the camera angle for each player. When this was discovered, the thought was to change the RTS_Camera script to have a network identity and be aware of these things. This worked well for the camera changing, but gave an error when running because the camera was not created until the player was either a host or client. The final solution was to change the camera position/angle only when the first player (the server) connects to the game.



## Burndown Report

![burndown](https://i.imgur.com/YjFvv0O.png)


## Conclusion
We ended up getting a lot and more than what we wanted to get done for this sprint. Though it’s not perfect, we still have a decent little game our hands that is fully playable for two people.
