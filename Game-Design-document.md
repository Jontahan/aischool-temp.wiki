# Game Design

## Objective

Player tries to prevent the power grid score from reaching zero. When it does reach zero, it's game over. When a building tile is destroyed in a level, 1 power grid point is subtracted. Each level has a small chance of spawning an item that increments the power grid score by 1 one a single random open tile.

When the player health reaches zero, it's game over.

The player's success is measured in how many levels it managed until reaching the game over state.

## Level design

Each level is a 8x8 grid of square tiles.

A tile may be of a special terrain type. The types are:

- Open
  - Agents can move to it when not already occupied by another agent.
  - Per level there is a small chance that 1 open tile in the level contains an item to increment the power grid score by 1. The player can move into the tile to pick it up automatically.
- Building
  - The thing that player needs to protect
  - The thing that enemy tries to destroy
- Water
  - Player agent can move into it just like open tiles, but can't fire weapons from here.
  - Enemies will drown and die.
- Mountain
  - For the purposes of our game, these are impassable obstacles.

When generating the level there needs to be a check that that all tiles of the open/water type form one continues whole and that all building tiles are either inside or on the border of it. No building should be unreachable.

## Procedure

At the beginning of a level, the player's health is reset and the terrain is generated.

Each level resolves in a turn-based fashion. A turn always has the following procedure:

1. Enemies spawn in at a fixed rate per level (eg. 1 per turn).
2. Enemies move to positions.
3. Enemies declare their attacks, including in which order.
4. Player moves to position.
5. Player declares its attack.
6. Attacks are resolved.
7. Victory counter is decremented by 1. When this reaches zero before a game over state is reached, the player moves on to the next level.