# My Dream Game

My ultimate dream game is a sandbox RPG where you can take on any role (as long as the game systems permit of course). You don't have to stick with the classic Warrior, Mage, or Rogue archetypes. You can play as a chef that's trying to get their restaurant up and running, a travelling musician seeking global renown, or a humble farmer that's trying to raise a family.

Over my lifetime I have played plenty of games (Daggerfall, Dwarf Fortress, The Sims, Kenshi, etc.) that come close to what I desire in my dream game but seems to be lacking in one aspect or another.

That's why I decided to just buckle down and create the game myself.

***

# Why Python & Tkinter?

When it comes to technologies that are used to make video games Python and Tkinter may not be the first things to come to mind. But there's one main reason why I'm using them anyways - and that's **simplicity.**

As someone who has started and stopped so many projects over the years - I _**need**_ to keep things simple.

Python is a relatively simple programming language which is why I think its often the first language most people learn. The same can be said about Tkinter. It comes with Python by default and is a great introduction into GUI programming.

Because of the overall premise of the game, technically, development could go on forever. While I wouldn't mind working on this for the rest of my life my real goal is to develop it enough to where it feels like a complete game. Keeping things simple allows me to reach that goal faster.

***
# What's in Adventure v0.1.0?

I've decided to name the game Adventure (after Dwarf Fortress' Adventure Mode). The main goal for Adventure's first version was to implement world generation and allow player movement throughout the world.

## Start Screen

First, we have the start screen where you can create a new save.

<img width="1366" height="768" alt="Screenshot (519)" src="https://github.com/user-attachments/assets/c598e038-a7d0-44bc-90e9-733ded793c24" />

## Content Screen

Next is the content screen, where you can select what kind of content you want to play with.

<img width="1366" height="768" alt="Screenshot (520)" src="https://github.com/user-attachments/assets/e63fc6a5-1bc3-4d48-9d41-da1499a264d0" />

The goal is to have most, if not all, game content loaded into the game through .xml files to allow for easy modding.

This file allows you to control the world generation settings by adding in generation rules, biomes and tile types.

<img width="800" height="450" alt="1_EK2iz_OqiHI24ynEqdYc3A" src="https://github.com/user-attachments/assets/be1ee453-2bdd-47f8-82c5-212d65b5d9e9" />

## World Generation Screen
The world generation screen is where you generate an overworld map for your game.

<img width="1366" height="768" alt="Screenshot (522)" src="https://github.com/user-attachments/assets/f0162e8f-68fc-4289-bc38-e9b9e5955ac2" />

As well as control the settings for local map generation.

<img width="1366" height="768" alt="Screenshot (523)" src="https://github.com/user-attachments/assets/1a39c772-1446-4886-80c9-b4d0d8aa9b03" />

he logic for this is handled by the [TerraForge](https://github.com/BriannaLadson/TerraForge) library that I wrote. The library, along with tutorials, are freely available on GitHub.

Once you have an overworld map generated, you can take a look at it to make sure its to your liking before continuing.

<img width="1366" height="768" alt="Screenshot (524)" src="https://github.com/user-attachments/assets/fda40199-c26d-4ac2-9996-73b2d80fec50" />

## Character Creation Screen

The character creation screen doesn't really do anything right now.

<img width="1366" height="768" alt="Screenshot (525)" src="https://github.com/user-attachments/assets/924a9d17-5bf5-44f3-82bc-bb01ba263cac" />

## Overworld Map
At the beginning of the game, the player is placed in a random location on the overworld map.

You can zoom in and out.

You can move around freely, as well as enter an overworld tile.

<img width="1366" height="768" alt="Screenshot (526)" src="https://github.com/user-attachments/assets/3f0647f1-4b12-4847-a34c-a20a68cfceee" />

## Local Map
When you enter an overworld tile, you're placed in the middle of the local map.

Like with the Overworld Map, you can move around freely.

If you leave the bounds of the local map, you're immediately placed back in the Overworld Map.

<img width="1366" height="768" alt="Screenshot (527)" src="https://github.com/user-attachments/assets/d3d809b3-61a3-4837-8eb2-f003dd0f22d2" />

***

# What's Next?

For the next update I'll be implementing mining. It'll work similar to the mining system in Kenshi.

In Kenshi there are ore deposits that stick out of the ground that players can mine. Once the completion bar is full, the player will receive an ore.