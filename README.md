# 🐘 Tile system

Technology places tiles around a target

### Features

Implemented using parallel systems that process data.

There is a tool that can be enabled in the game that will display information about the technology:

- Display the list size and its name:

- Tile.

- AddedTile.

- RemovedTile.

### Structure

Data:

- Tile - the current list of tiles.

- AddedTile - added tiles.

- RemovedTile - removed tiles.

- TilePrefab - the tile prefab used for rendering.

- Target - the player's target.

- IndexPosition - the current index position.

- TileSize - the tile size.

Systems:

- TileSystem - manager.

- TileTracker - tracks the player.

- TileAroundTargetSystem - populates the tile list.

- TileVisualizationSystem - displays tiles in the scene.

- TileService - filters tiles by adding and removing them.