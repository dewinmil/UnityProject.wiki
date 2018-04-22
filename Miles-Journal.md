**1/11/2018**

Created Journal
***
**1/12/2018**

2.5 hours

Created selectable moveable object/character on a flat plane with a cursor sprite and third person camera.
***
**1/18/2018**

1.5 hours

Created a very simple in game UI with an ability menu, end turn button and settings button
***
**1/19/2018**

1.5 hours

Crated variable health and action bars for characters that rotate with the screen
***
**1/20/2018**

4 hours

Made part of the UI character specific and created new spells that effect both health and AP. I also created a character specific event system to handle these abilities. I spent a large amount of time patching so that upon casting a spell upon a target you would not select them as well as and or instead of the castor.
***
**1/23/2018**

6 hours

Wasted a massive amount of time running down a rabbit hole involving quaternions only to realist the problem wasn't actually hard. Did change the UI a little bit, added sprites to show who you have selected, created the beginnings of a spell indicator, fixed issues where clicking to select powers (or anywhere else on the UI) would move your unit.
***
**1/24/2018**

5 hours

Created a much better spell indicator, fixed a few problems with unit deselection while casting and then revamped the abilities script so that you can more easily make spells. I also added hotkeys into the game and made it so that re-selecting a spell would deselect it instead of doing nothing.
***
**1/29/2018**

1 hour

Worked on slide show presentation for the feasibility study.
***
**1/30/2018**

3 hours

Made it so that you can move units other than unit1 / associated the selected unit with the board. Also spent a bit of time making some spell prefabs which required me to download and learn a bit about Krita.
***
**1/31/2018**

2 hours

worked on spell animation.
***
**2/2/2018**

1.5 hours

Watched tutorials & worked on spell animation.
***
**2/5/2018**

3.5 hours

Worked on spell animations and imported part of a particle ribbon library to be used in spell effects. Fixed issues with spell rotation at run-time and can now create non-moving spell animations at when casting (just render to screen, they are not triggers, they don't move, they just render at this time)
***
**2/7/2018**

5.5 hours

Made it so that spell animations appear over or move towards and explode upon their intended target. Also made it so that damage / healing is applied as the target is hit by the spell effect rather than as it is selected.
***
**2/12/2018**

1 hour

Commented the majority of my code to make it more understandable to my group and I fixed an issue where upon casting an ability on a target, that the target would be associated with the tile-map and prevent the castor from being able to move.
***
**2/13/2018**

2.5 hours

Added spell animations, fixed a few minor issues with spell placement and added in spell tooltips.
***
**2/15/2018**

1.5 hours

Searched for and imported more spells and edited them to be usable with our ability manager.
***
**2/17/2018**

3 hour

Added sound effects to all spells and edited the sound manager to play them as appropriate (wasted a lot of time trying to get the sounds to fade off after hitting the target) also made it so that a dead character cannot cast and got rid of a lot of unnecessary files. Pulled changes from merge branch.
***
**2/18/2018**

5.5 hour

Worked on the slide show presentation and the sprint 1 doc. Spent a large amount of time merging everybody's work into a single working branch and made edits to their work to make it run better. Also moved Marks menu's into the game itself and switched the characters over to Dylan's animated rigs.
***
**2/22/2018**

7 hours

Implemented multiplayer, majority of time spent trying to get spells to work in multiplayer space.
***
**2/23/2018**

1 hour

Worked on syncing spells
***
**2/26/2018**

4 hours

Worked on syncing spells
***
**3/5/2018**

6 hours

Now all spell animations show up on both the client and server. Still need client damage to show up on server. Also tried merging with Danny's Game Master object without any real success.
***
**3/5/2018**

3 hours

Both players now spawn 5 characters in a line and I changed the radius in which units are selected.
***
**3/14/2018**

3.5 hours

Cleaned up a lot of small errors / spells no longer move if the character does, damage applies correctly again, teams now have different colored rings to differentiate them and I added functionality to the end turn button.
***
**3/17/2018**

3 hours

Finally synced up the end turn button so that if it is clicked on the client, that is reflected on the server.
***
***
**3/18/2018**

1 hours

discord with group, created slideshow, added sound to end turn button
***
**3/28/2018**

2 hours

Worked on making a leader object with end turn condition
***
**3/30/2018**

1 hour

Now must connect to game before being allowed to press play button / created a leader object but it has issues spawning.
***
**4/2/2018**

3 hours

End turn button can only be pressed on your turn and it's sound is now synced. Now spawn 5 unique skinned units for client and server & changed spell animations for the leader objects.
***
**4/2/2018**

2.5 hours

You can now safely disconnect from the game and it simply reloads the menu and allows you to begin another. This also applies for the win or lose game condition. Also took a bit of time to merge changes / fix conflicts with merge branch.
***
**4/5/2018**

1 hour

Helped Danny to sync the number of tiles you are allowed to move from client to server.
***
**4/8/2018**

5 hours

Made large changes to spell scripts, can now more easily add and cast new spells and the ground highlights to show the rang of your spell. Also overhauled the spell range system such that it now makes sense - 1 unit of distance for one tile. Moved the canCast function to the abilities script and allowed for spells to impact on objects labeled "Terrain" though I still need to call the onHitAnimation.
***
**4/9/2018**

4.5 hours

Added melee attacks to the knight, spear-men and warrior classes. Got on discord with Adam and helped him with a couple of small errors with stuff utilizing my code. Worked on the sprint 3 report and slideshow.
***
**4/10/2018**

4.5 hours

Added in UI sound, edited melee sound animation and rebuilt code lost from merge the previous night. Also completely overhauled the environment.
***
**4/11/2018**

9 hours

Synced animations between client and server, created new spells for all melee classes / made them all unique. Edited spell scripts and spell animations, balanced game and worked through network issues with Danny.
***
**4/16/2018**

3 hours

bug fixes
***
**4/18/2018**

4.5 hours

Changed tool-tips and icons with Danny and Adam, then I did a lot of play-testing and debugging with Danny.
***
**4/22/2018**

3 hours

Fixed issues where you could not select through unit status bars and made it so that status bars go away upon death.
***


**Total Time Spent**

124 hours
***