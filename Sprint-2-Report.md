To see the report with all the correct formatting and images, see this link: https://docs.google.com/document/d/1TZpRZbrXwNNYflFLyIl8L8xjfErncYpTiBCsJoz1skQ/edit?usp=sharing

# Sprint 2 Report

## Introduction
We are creating a game with the temporary title of ‘Battle Chess’. In the game, there will be two teams who each have a set number of units. The game will be a turn based strategy style game that takes place on a hex tile board. The flow of the game is as follows:

* Each person begins by placing their units wherever they want on their side of the map
* There are a number of unique units to be selected from, including the team leader. 
* Players attack each others units using various attack styles such as magic, ranged and melee attacks
* When the team leader is killed, the game is over and the opposing team is the victor. 

## Intended Progress

### Multiplayer Implementation
We made the decision to implement multiplayer this sprint rather than in sprint 3. The multiplayer is intended to support LAN games as well as ones hosted on the unity servers across the internet.  

### Limit Movement
Allow the characters only move a certain number of tiles per turn.

### Units Can be Killed
All in game units will be killed or rendered useless when their health bar goes to zero. This will include a death animation.

### More Animations
Create animations for all actions in game, and improve the already existing spell animations where necessary. 

### Turn Changing Logic
Players can select a button on the screen to end their turn and let the other player perform actions for their own turn. Only the current player can change units and cast spells.

### Improve Overall Look
Make the game look a little bit less prototyped, give it a better environment and some new models. 





## Progress Reflection

This sprint had a lot more going on than the previous, and that was mostly due to multiplayer. It wasn’t hard to implement, but syncing everything between clients was tough programatically and conceptually at some points. Overall, multiplayer works better than we had hoped for, and the game looks much better than it did in the previous sprint as well. 

## Problems Encountered

### Multiplayer Implementation
Multiplayer was initially very easy to set up. Connecting two clients together was made simple by Unity’s network manager. However, the real issues popped up when we had to synchronize values and animations over the network. Eventually we got the system down pretty good, but debugging server code and client code simultaneously was not fun and required a lot of trial and error. 

### Limit Movement
This turned out to be much more challenging than anticipated. Because the board is made of hexagons, every other row is one tile to the right than the previous one. This makes identifying what tiles the unit can move to difficult, whereas if the board were just a regular square grid it would be trivial. Eventually an algorithm was created so that units could walk a set number of tiles away from them. When selecting move on a unit, the tiles they could walk on are highlighted and they can only move to those tiles. 

### Turn Changing Logic
This was a challenge because we needed to sync the turn changing values between both clients and also make it so that clicking the end turn button when it’s not your turn will not end the turn for the other player. 


## Projected Progress

### Using AP and Changing Turns
We want AP to be considered when choosing between movement and using spells, so we plan on expanding the movement a bit more. 

### Class Archetypes
We have the models and animations set up for all the class archetypes that we would want, all that needs to be done now is implement each one and give them a unique feel. 

### Make the Game Winnable
Currently, you cannot win the game. The framework for everything we would want to do is more or less implemented now, so making the game playable and winnable will be out number one task. 

### Improve UI
The UI needs to display more things such as whose turn it is and the AP cost of the selected ability or movement.

### Melee Combat
We would like the ability to fight others at close range, currently we only have ranged based spells

### Implement AI
We hope to implement an offline mode where the user will play against a bot.

## Burndown Report

![Burndown](https://i.imgur.com/ZkLs2h3.png)


## Conclusion

We are on track and ahead of where we wanted to be for this sprint. Getting multiplayer working correctly was a big boost and now we can focus on polishing the game and making it playable. 

