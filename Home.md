Welcome to the AghsClone wiki!

This game is being developed in Unreal Engine 4 with the primary goal of recreating the Aghanim's Labyrinth game mode from the game Dota 2. In order to be flexible with other possibilities, it was decided that a replication of most of Dota's basic gameplay possibilities would be implemented. The important ones that should be implemented in order to recreate Dota's mechanics were determined to be as follows:

- RTS style auto attack system
- RTS style unit selection
- Flexible modular ability system
- Purchasable items
- RTS style fog of war
- RTS style command system

## Architecture Introduction

In order to implement all of these things in a flexible, future proof way, the architecture needs to be carefully considered. Consider a generic unit (character) in Dota 2. It has many systems contained in it that must interact with each other as well as provide usable interfaces to external systems as well. 

As an example, let's think about the maximum health of a hero unit in Dota 2. There are many things that might affect this value within the unit and external to it. Items, abilities, base stats, status effects, and auras are the big things that can affect maximum health. There are many ways to approach how exactly to get the single value that we need from all of these other things. We could have a one value stored that gets modified whenever abilities, items, etc. get changed. This could perhaps be a processing efficient method but doesn't seem very robust and would be very dependent on the additions/subtractions that happen when, say, an item is added or removed from the inventory. These types of design decisions quickly add up to be either elegant and modular or a pile of spaghetti very quickly and need to be approached very carefully. Hopefully the design lain out here turns out to be the former.


## The Unit

The unit is the fundamental controllable entity in AghsClone. Most of the important architectural decisions have been made around how interactions (programmatically and in gameplay) with a Unit should be made. 