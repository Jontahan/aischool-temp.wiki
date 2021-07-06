Some facts:
- Finite level, eg 15x15
- Base is always in middle, tiles directly right next to base are kept free in generation.
- Player starts on a random tile next to the base (in the zone that is kept free)
- A constant number of enemies, eg. 5, spawning around the map
- Enemies start underground, and will emerge after eg. 10 steps
- Player can kill enemies either by shooting them, or by stepping on them (only when buried)
- Both enemies and the player can be killed by one bullet
- Trees can be destroyed by 3 bullets (from both enemies and player)
- The base can only be attacked by melee, and has 10 hp (-1 hp per melee attack)

Arguments:
- The burying/spawning mechanism of enemies solves the problem where the PCG wil just make enemies spawn right next to the base
- Having an invincible player could work as well, making it a slightly different game
- Landscape obstacles serve both the player and the generator, as it will delay the player from killing the enemies, but also delay the enemies in killing the base

Generator parameter:
- Enemy spawning pattern
- Enemy AI (eg. probability of random movement vs pathfinding)
- Landscape generation

Rewards/Penalties:
+ Killing enemies, both by shooting and stomping
- Base losing hp

Win/Loss Condition:
- All enemies are killed (win)
- Base is destroyed (loss)
- Player is killed (loss)
