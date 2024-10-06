# Design

## Goals for this session

A more practical understanding of how to begin designing a game
Some early milestones and documentation

    Design is about making decisions

We start with the big decisions

who is it for?
why would they play it?

Others
how long does it take to play
how many players

If it isn't written down, it did not happen.

We will document the decisions above in a *one-sheet* (aka pitch document or one-pager)
description in Rogers
convince someone to build your game in ~90 secs

## Parts of the one-pager

Game title
Intended game systems (platforms)
Target age of players
intended Entertainment Software Rating Board (ESRB) rating
A summary of the game’s story, focusing on gameplay
Distinct modes of gameplay
Unique selling points
Competitive products. 

Think of this as determining where your game would be shelved in a game store, and what it might say on the box. (Despite the fact that most games are no longer sold in stores or come in boxes, the point is valid.)

    Design is purposeful.

Unification: 
What is the theme or point of your story?
What experience are you trying to give players?
How is this communicated?
artwork
dialog
sounds and music
mechanics. Yes, mechanics. Platformers are typically upbeat, because jumping. Sneaking, whispering, fighting, and running can all impart mood to a game.

Story Progression

How does your game start?
character alone on the screen
cut scene
instructions
How and when are new elements introduced?
how do I know how to interact? Or is that the game?
How do I track progress?
does it get harder? 
does my character learn or gain abilities?

Game Play

- Win condition(s)
  - is there a lose condition?
Death, respawning, limited lives, …
Checkpoints, explicit save, restart
Linear or open world?
Loot?
Powerups?

Player Characters

Point of view (first person, third person, narrated, ...)
Thoughts or emotions -- how (if) revealed?
Movement and abilities
Inventory?
Weapons
Armor, clothing
Consumables
Special equipment (e.g. ropes, flashlight)


Environment

How many levels?
indoor, outdoor, or both?
Lighting, sound
Passage of time (day, night, seasons, …)
How big are they?
How are they connected?
Complexity (e.g. wildlife, furnishings, random stuff)
Loot?


Controlling scene transitions

Remember, videogame design is software design.

Controlled by player character (scripts)
works for very simple games with one player instance
Distributed control
most difficult
almost a necessity for very large games
Game controller class
Goldilocks zone
keeps game state and references to important objects

This is one quick example of the implementation details associated with design decisions.

NPCs

How many?
What roles?
allies/companions
enemies/bosses
merchants
extras
Dialog?
Role in story (e.g. quest givers, gatekeepers)

Mechanics
Hazards or traps?
Affordances
ladders, doors, things to climb, buttons, switches, …
Navigation and movement
Combat
Puzzles
Clues
Codex or journal?

**These are all things we need to decide before we can really start building a game.** They will be covered in your first real design document (GDD).


Early milestones:
Does your game have a title screen or sequence?
Introduce your character?
How do I know what to do?
What happens when I win?
rewards
high scores
Can I lose? What happens then?
Are there credits?
Can I restart the game? Under what conditions?

