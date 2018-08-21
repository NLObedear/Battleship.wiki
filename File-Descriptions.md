# SRC
* DeploymentController.vb
> Controls the players actions during the deployment phase
* DiscoveryController.vb
> Controls Battle Phase
* EndingGameController.vb
> Managing interactions at the end of a game
* GameController.vb
> Manages the game, and user input
* GameLogic.vb
> The Main game Loop
* GameResources.vb
> Holds the file locations of resources which are to be loaded at runtime
* GameState.vb
> Manages Gamestate, Used to control the actions and view of the player
* HighScoreController.vb
> Collects and Displays lists of high scores
* MenuController.vb
> Draws the menus and manages user input
* UtilityFunctions.vb
> Contains methods for drawing and Mouse interaction

## SRC / Model
* AIHardPlayer.vb
> Contains the hard difficulty for the AI. Contains logic that allows it to accurate find out ships and destroy ships quickly.
* AIMediumPlayer.vb
> Contains the medium difficulty of the AI. Contains logic that is lesser to that of AIHardPlayer.
* AIOption.vb
> Manages the different AI levels: Easy- Random shooting, Medium- Logical shooting, Hard- Medium but removes shots when there is a miss.
* AttackResult.vb
> Contains the base AI for the AIPlayer, which is inherited by the other AI.
* BattleShipsGame.vb
> Contains vital information for the game- manages how the two players are added, ensures ships are deployed, allows shooting and manages turns in gameplay and check if ships are destroyed.
* Direction.vb
> Enables the direction of the ship can be changed- reorientated from horizontal to vertical and viceversa.
* ISeaGrid.vb
> The read only interface of a grid. Allows each player to see and attack their opponents grid.
* Player.vb
> Contains the info to manage it's own player grid, can see an enemy grid, and also check if ships are deployed and if all ships are destroyed.
* ResutOfAttack.vb
> Contains details for the result of an attack once a shot is made. ***same as AttackResult**
* SeaGrid.vb
> Manages grid where ships are deployed. Uses ISeaGrid and SeaGridAdapter (to mask position of ships).
* SeaGridAdapter.vb
> File that allows for the change of sea grid view. Changes to a sea tile instead of a ship tile when a ship is presented.
* Ship.vb
> Contains all the details about the ships including it's name, size, number of hits, location etc. It can add tiles, remove hits taken and if it is deployed or destroyed.
* ShipName.vb
> Contains the name of all the ships in the game.
* Tile.vb
> File that makes tiles know the location of themselves on the grid- if it has a ship or if it has been shot.
* TileView.vb
> Contains the values that are visible for a given tile.