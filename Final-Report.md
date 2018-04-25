## Abstract
Unity is a powerful game engine used by many creators to create popular titles such as Cities: Skyline, Cuphead, and Rick and Morty: Virtual Rick-ality. It allows for easy implementation and testing all things that game creation needs. You can add 3D models or 2D models and scripts in a drag-and-drop environment. This alleviates a lot of the work on the developer in the visual portions of coding. This is because you can visually place objects in the environment and Unity will keep track of their position and other aspects. For the capstone project, we created a two-player turn-based strategy game named Battle Chess.

Battle Chess was made to teach us about Unity, C#, and multiplayer integration. This game uses C# for the scripting and Unity’s own network manager to handle the multiplayer side of it. The game makes use of unique characters that all have unique abilities and attributes. This makes for a dynamic game that takes some time to understand due to the distinct differences between all the different characters. All of the gameplay is on a tile board of hexagon tiles as it allows for a more complex use of tile movement for the characters at play.

## Introduction
The idea behind Battle Chess was to create a game that had the strategy of chess, but the modern day look and feel of an action RPG. Battle Chess starts out with two players who have the same number of units that start on opposite sides of the board. Players are encouraged to use strategic positioning like they would in chess, as well as planning out what units you want to prioritize. The game has five different types of units, each with their own unique abilities, movement types and more. By learning what each unit’s strengths and weaknesses are, a player can win a game by exploiting those on the battlefield.

Players will interact with the game by either clicking on the UI elements created for this game, or using keyboard shortcuts setup intuitively for each ability. 

Winning a game of Battle Chess is simple: eliminate the enemy leader. After the enemy leader has fallen, the winner will be greeted by a ‘You Win!’ screen before starting a new game. Therefore, it is in the player’s best interest to protect their own leader with other units, as well as using their units to also attack the enemy leader. Understanding how all the game units function is key to understanding the game. 

![Battle Chess](https://i.imgur.com/rNNTaNg.png)
_Image of what a game of Battle Chess looks like_


## Battle Chess

### Why Unity?
We chose Unity because it’s know to be a great platform for beginners to learn how to make a game. Unity has often been considered the little brother to other engines like Unreal and Crytek, however recently Unity has become one of the most powerful game engines out there, and it’s totally free. Along with that Unity scripts are written in C#, which some of us had a lot of experience in. 

### Game Design
The game is a two player online turn based strategy game, which allowed for a lot of creativity as well as solving many interesting problems. Making a strategy game is a lot more complex in terms of the amount of game logic code that needs to be written behind the scenes, which was a fun challenge and required applying knowledge from our classes at GV. 

The game was intended to play at a similar pace to that of a chess game, so we had to do a lot of things like balance movement, character stats and board size to get it in a state we felt was playable.





### The Board
We chose to do hex tiles as opposed to the classic square tile that typically used in turn based strategy games. Hex tiles offer two extra entry points on each tile, meaning new strategies could be used. Hex tiles are also much more difficult to implement compared to square tiles. This is because of how hex tiles are arranged. 

![Hex Board](https://imgur.com/nr0wCIf.png)

The above image shows how we chose to arrange our hex tiles. Essentially, the board is a double array of tiles where every other row is shifted half a tile horizontally. Programatically, this works great, because the array can be structured just like an array for a board of square tiles where the first element is the X coordinate and the second element is the Y coordinate. However the issues came with the actual displaying of the board. Because of the horizontal shift and the two extra entry points on each tile we had to account for more things when implementing features like unit pathing and move highlighting.









### Unit Pathing
To perform the pathing of the units we implemented a famous pathing algorithm known as Dijkstra’s Algorithm. Dijkstra’s Algorithm finds the shortest path between two nodes on a graph at a fairly fast speed, so it was perfect for pathing units along a tile based board. The algorithm works because the tile map is stored as a graph essentially, where each tile has a list of its neighbors as well as the distance to those neighbors. If a neighboring tile is occupied, we set the distance to that neighbor to be infinity meaning it’s impossible to move to it. When it finds a neighbor with a weight less than the previous neighbor it checked, we move on to that node, check its neighbors and continue doing the same thing until we reach the destination. This is not exactly how it all works, but that is a general idea of what is happening when a player moves a unit across the board. 

Getting this to work with hex tiles was tricky, as it depended on whether the node was on an even or an odd row to determine what hex tiles it would be neighboring. As shown in the image below, having the node on an even row has different neighbors compared to the odd column. 

![Hex Board 2](https://imgur.com/lnPNmBA.png)




### Tile Highlighting
When moving a unit, it’s useful to be able to visually see what tiles the unit can move to. Each unit has a certain number of max moves they can move a turn, as well as an AP cost to move per tile. For example, the warrior can move four tiles per turn at a cost of two AP per tile moved. Initially, clicking on the move ability would highlight the board assuming they could move up to four tiles that turn (as long as they have the AP to do so). The result would look like what is shown below. 

![Tile Highlight](https://imgur.com/u0X4Byh.png)


The radius of the highlight will change if the unit moves or uses up AP during the same turn.  This was where the main challenge of getting this to work came in, making the highlighting dynamic. Doing this on square tiles would be trivial, however because of the horizontal shift every other row of a hex tile board there are many scenarios that need to be accounted for. Such scenarios are; whether the unit has an odd or even number of moves remaining that turn and whether the unit is standing on an odd or even row. Many different algorithms were tried but only one worked efficiently and worked with all numbers of movement. Essentially, we build each quadrant around the unit separately, and check if the tile could actually be reached and occupied. Doing so was the simplest way to implement, as we could build a function for each quadrant and keep the logic separate from one another. This let the code be more readable and much easier to track bugs down. 





### Multiplayer
Having multiple people connect and play with each other is essential to this game and so we decided to implement online multiplayer using Unity’s online services. Unity comes prepackaged with a suite of multiplayer tools that make setting up your own online game relatively simple. To actually get the game states of the server and client to sync completely however, can take a bit of knowledge on the way the unity’s networking operates. 

When networking with unity as a general rule of thumb, you are going to want to begin most actions on the server. The reason for this is that the server can use a [ClientRcp] function to run that action across all clients. Should you not run all actions off the server using [Command] functions and then in turn have that server run these actions across all clients then you will end up with multiple game states. The reason for this is that if you cast a fireball spell on the client, then that fireball and any damage it applies will not show up on the server. The server must be informed of this action for it to take place.

To give an example of this, let’s assume that a unit is moving to a different tile on one client. To tell the other client what just happened we do the following:
Call a [Command] function while passing in the new location of the unit.
The server will run this function (as it is tagged with [Command])  updating its own copy of the board and marking the tile the unit moved to as occupied.
The server will then pass this location to a [ClientRpc] method  which will run on all clients.
Each client will then upon running this method update their own boards to reflect the change made on the original client.

This is the general way in which we sync all events and values across the server and clients. The server will receive the change, and then update all clients accordingly.

## Software Engineering Code of Ethics and Practice
_1.01 - Accept full responsibility for own work._
Each group member was assigned a set of issues and took full responsibility for the work put into each issue.

_1.06 Be fair and avoid deception in all statements._
This helped our team be straightforward and honest with each other.

_3.02. Ensure proper and achievable goals and objectives for any project on which they work or propose._
We achieved this through our feasibility study and projected progress before each sprint.

_2.02. Not knowingly use software that is obtained or retained either illegally or unethically._
Everything used for this project was obtained legally and all work completed ethically.

_3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work._
We made sure to debug as we worked as well as extensive play testing when the work was finished.

_4.03. Maintain professional objectivity with respect to any software or related documents they are asked to evaluate._
Whenever we reviewed our work (sprint reports, presentations, project code), we were able to take a step back and look at it with objectivity.

_5.02. Ensure that software engineers are informed of standards before being held to them._
As we all worked on the prospectus at the beginning of the semester, we made sure that every member was aware of the standards.

_5.04. Assign work only after taking into account appropriate contributions of education and experience tempered with a desire to further that education and experience._
All levels and fields of experience were taken into account when determining each members role and issues. 

_7.05. Give a fair hearing to the opinions, concerns, or complaints of a colleague._
All group issues were solved as a team. We maintained constant communication throughout this project.







## Teamwork Reflection
We as a group had online meetings exclusively whenever major issues arose or important topics needed to be discussed. This flexibility worked best with our individual schedules. But since it wasn’t a set time every week or so, sometimes certain issues would arise from lack of communication. This was usually handled with a bit of extra effort, but it could have possibly been prevented with a set schedule. Though the communication was lacking in areas, we found to still get what we wanted done. If we were stuck on issues, we were all open to helping in order to achieve a finished product, even though we all mostly had set areas of things to work on. Danny worked on the tile map and movement. Miles worked on the unit unique archetypes. Those two shared working on the multiplayer integration. Dylan worked on the visual portions of the characters and map. Adam worked on the user-interface of the game. Though, we all helped when needed on other portions of the game also. This separation of responsibilities worked well and resulted in a well-rounded game in both what the user sees, as well as what is going on in the backend.

## Conclusion
In the end, our team was able to develop fully functional multiplayer game using the Unity engine that runs very well. Utilizing the built in functions and multiplayer, we were able to create a fun, enjoyable two player game. The one feature that was scrapped was the AI. This could be a future application to the game, but it did not go along with the theme of creating this multiplayer game.

### Major Challenges Encountered
Our team did a great job constantly communicating and working on problems together. This resulted in a smooth project with almost no major challenges. Although we did a good job of avoiding them, we did run into a couple challenges. The first major challenge happened when we implemented the multiplayer and the Unity network. When using Unity, the classes that use the network need to be structured differently than classes that do not. This caused problems because we had classes already written and were forced to modify existing classes to meet the requirements of the network.

Another challenge we faced sporadically throughout the semester was with git and merging our branches. Even though we were very organized about merging, problems still seemed to pop up. There were a few times when a team member would pull the changes and a game that was working fine on one member’s computer would completely crash on the other’s. The worst case of this happened the night before our sprint three presentation. After some reverting and tweaking, we were always able to make it work again.

### Keys to Success
Overall, our team was very prepared to complete this project. Due to previous classes we have all taken, we were familiar and proficient in areas like git, project management and planning. A major reason that this project ran so smoothly is the frequent team meetings and communication. We tried to meet at least once per week and kept constant communication every day in between. All of these things made this project very enjoyable.
