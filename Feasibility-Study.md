# Feasibility Study



## Overview
In this project we are seeking to build a tile based strategy. The game as it stands will involve two players, or one player and an AI that each face off with a selection of units of differing classes. We will be using the Unity engine to both construct the game and to create it’s multiplayer framework.

## Languages:
We will be using C# for all programming. Unity integrates with Visual Studio quite nice so writing C# code in VS and executing it in Unity is quite simple. 

## Frameworks & API:
We will be using Unity as our game engine. Unity is very easy to start out creating a game in, and is fairly easy to learn. However it does not sacrifice features for its ease of use, Unity has recently become one of the most powerful game engines available to the public, free or paid. With Unity, we will be able to do things from creating in game UI, to advanced character animations. 

## Repository Organization
We set up our git repository such that each and every member has their own individual branch to work on. The master branch has some restrictions in that we cannot push up to the main branch without review from at least one of the other members.  As such we have another merge branch where everyone is pushing up their charges. Only after coming together as a group, finding that we have all pushed our changes to merge, and determining it to be stable will we merge it with the master branch.











## Division of Labor
In general, we don’t have assigned positions or areas of work for each of us. However we do each have ideas and things we would want to implement. Below is an idea of what each of us will be doing through the first sprint. This is a flexible list, as we are constantly going to be adding features as we develop the game. 

* Danny - Working on creating tile map and movement.
* Miles DeWind - Creating in game UI and character spells.
* Dylan Shoup -  Character textures and animation.
* Mark Bailey - Main menu with sound and brightness settings.
* Adam Caldwell - Using AP and changing turns.

Everyone is new to unity and game development so we distributed work by interest and the amount of time we estimate the task will take and how long each person has to work on it.

## Work Policies
As stated before we made it so that nobody is allowed to push up to the master branch without getting the approval of at least one other group member. We also decided that we would, as we all had the same amount of experience in Unity, assign work by how much free time that particular group member had during that week or sprint. That is to say if I could work on the project for only around 8 hours one week, and another group member could work for 15 hours, then they would be assigned a harder task.

# Non-trivial Requirements

## Multiplayer
We plan on using the Unity plugins for multiplayer. Since our game is going to turn based, we can send information after each ability use. This allows us to limit the amount of information being sent over the network by not having to send information “live” as it happens.








# Deliverables

## Sprint 1
We want to have the core functionality of the game more or less completed by sprint 1. By having this done by the first sprint, we can spend the other sprints making the game more finished. 

The game board should be fully traversable by in game units, with a pathing algorithm implemented. 

Basic combat will be implemented so that units can do damage to one another. 

Implementing a basic UI to display things such as unit health and abilities.  As well as signaling to the user things such as whether a unit is currently selected, casting a spell, or otherwise.

A basic main menu will be displayed when starting the game. In the menu, you can start the game and adjust a few settings that are yet to be determined. 

Create two teams that can be switched between as units run out of AP or the user selected the end turn button.

Implement a number of character archetypes to add variety to the unit roster.

## Sprint 2
Have the game be playable so that two players can play together on the same computer, with one person remaining as the victor.
 
Animations for basic gameplay will be created. This includes things like movement, unit death, and basic combat. 

We would like to have a very basic AI created so that users do not have to play against one another. 

Sound for basic gameplay will be implemented, as well as general game music.


## Sprint 3
Polish the game to ensure that everything feels smooth and natural / no clunky movement or spell-casts.

Ensure that all character movement, spells and abilities have fluid animations set to them.

Have every movement, spell, button press, etc, have its own unique sound.



