# Slingshot Baguette
For this assignment your task is to create a small web based game called Slingshot Baguette. 
## Game Rules
### The game has the following rules:
- A human player and an NPC are each given a set number of lives.
- A random number of loaves of bread are loaded into a basket. There is a random number of "fresh" and "moldy" loaves, that the human player is told at the start of the round.
- As the active player, you may either choose to slingshot your self with a loaf, or a computer controlled NPC.
- When either the player or the NPC slingshots a bread, it is removed from the basket.
- When the active player chooses to slinghot themself and the bread is moldy, the active player loses a life and their opponent becomes the active player.
- When the active player chooses to slinghot themself and the bread is fresh, they do not lose a life and get another turn as the active player.
- When the active player chooses to slingshot their opponent and the bread is moldy, their opponent loses a life and becomes the active player.
- When the active player chooses to slingshot their opponent and the bread is fresh, neither player loses life and their opponent becomes the active player.
- If the basket is empty, it is reloaded with a random number of loaves of bread. There is a random number of fresh and moldy loaves of bread that is told to the human player again.
- The game ends when one player has lost all of their lives. The winner is the player who survived.
### The NPC may have the following behaviour:
#### Easy
- When the NPC is the active player, they slingshot themself 75% of the time.
#### Normal
- When the NPC is the active player and there is only 1 loaf left in the basket, they will slingshot it at their opponent if it is moldy and at themselves if it is fresh.
- When the NPC is the active player and there is more than 1 loaf of bread in the basket, they have a 50% chance of slingshotting themself
#### Hard
- When the NPC is the active player and there is only 1 loaf left in the basket, they will slingshot it at their opponent if it is moldy and at themselves if it is fresh.
- When the NPC is the active player and there are ONLY fresh loaves in the basket they will continue slingshotting themself until the end of the round.
- When the NPC is the active player and there are ONLY moldy loaves left in the basket they will slingshot their opponent.
- When the NPC is the active player and there is more than 1 loaf of bread in the basket and their are still fresh loaves and moldy loaves, they have a 40% chance of slingshotting themself
#### Extreme
- When the NPC is the active player and there is only 1 loaf left in the basket, they will slingshot it at their opponent if it is moldy and at themselves if it is fresh.
- When the NPC is the active player and there are ONLY fresh loaves in the basket they will continue slingshotting themself until the end of the round.
- When the NPC is the active player and there are ONLY moldy loaves left in the basket they will slingshot their opponent.
- When the NPC is the active player and the next loaf of bread is moldy, they have a 75% chance of slingshoting their opponent. If it is fresh, they have a 75% chance of slingshotting themself.

### Extensions
For this assignment, you must include at least 1 of the following extensions for it to be considered complete. To achieve full marks, you must include at least 3.

#### Double or Nothing (Multiple Rounds)
When the round ends, the player can choose to continue into a new round to double their score if they win, or return to 0 if they lose.
#### Special Item: Peek
Players can randomly be given items between rounds. During a round a player can use a peek item to check the next loaf of bread before firing. Decide on an item that could represent this in the context of Slingshot Baguette.
#### Special Item: Remove
Players can randomly be given items between rounds. During a round a player can use a remove item to remove the next bread from the basket without firing it. This does not count as their turn, and they can see what kind of bread was removed. Decide on an item that could represent this in the context of Slingshot Baguette.
#### Special Item: Extra Turn
Players can randomly be given items between rounds. During a round a player can use an extra turn item to take 2 turns in a row. The item must be used before the player fires the slingshot for their turn. If they would get an extra turn from slingshotting themself, this extra turn is in addition to that. Decide on an item that could represent this in the context of Slingshot Baguette.
#### Special Item: Heal
Players can randomly be given items between rounds. During a round a player can use a heal item to regain 1 life. Decide on an item that could represent this in the context of Slingshot Baguette.
#### Persistant High Score
The high score is recorded and maintained between rounds. The variable is also saved in local storage for the browser so that when a player comes back their high score is persistant.
#### NPC Difficulty Settings
Before starting a game, the player may choose to select difficulty options for the NPC following the logic outlined above.
#### Local Multiplayer
The game can be played against an NPC, or the player can choose to play locally with a friend on the same device. The turns for active player then switch between two human players instead of a human player and an NPC.
#### Custom Extension (Talk to Mr. Forsyth)
You may have an idea for an extension that is not outlined above. Come talk to Mr. Forsyth to see if it is something that can be included in your project as an extension. You may choose multiple custom extensions, but each of them must be approved.

## Assignment Requirements
### Must Haves:
- An array that keeps track of the bread basket contents.
- A way to randomly load the bread basket. The bread basket must be reloaded if it is empty but the game is not over.
- A way to communicate to the player at the start of the round how many "moldy" and "fresh" loaves are in the basket.
- A way to track the active player (human or NPC)
- A life system for the player and NPC
- A way to "slingshot" loaves of bread and remove them from the bread basket
- A way for the player to choose who to slingshot on their turn
- A way for the NPC to choose which player to slingshot (by default it should follow the Normal difficulty level)
- Logic to ensure that slingshotting a moldy loaf deals damage
- Logic to ensure that slingshotting a fresh loaf does not deal damage
- Logic to verify when the active player should switch
- Logic to check if a player has lost all their lives and declare a winner
- A way to communicate the following key events to the player:
    - They have become the active player
    - When they have fired a loaf of bread (who they fired it at, and what the results were)
    - When the NPC has fired a loaf of bread (who they fired it at, and what the results were)
    - When a player loses life
    - When the basket is reloaded
- A score system. This can be based on lives remaining, how many times they slingshotted themselves vs their opponent, or how many lives their opponent had when the human player lost. The specifics of the score system is up to you.
- First Extension
### Optional (required for full marks)
- Second Extension
- Third Extension