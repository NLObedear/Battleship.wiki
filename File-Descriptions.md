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

## Resources / Images
* deploy.jpg 
> Image for the deployment phase of the game
* deploy_button_hl.png 
> Image for the deploy button
* deploy_dir_button_horiz.png
> Image for when deployed horizontally
* deploy_dir_button_vert.png
> Image for when deployed vertically
* deploy_play_button.png
> Image for button to start playing
* deploy_randomize_buttone
> Image to randomize ship placement
* discover.jpg
> Image for the playing field while in game- the grid and details on HUD
* explosion.png
> Spriteset to make the explosion animation
* fdFile.png/fdFolder.png/FileDialogFiles
> Used for FileDialog- not in game
* loader_empty;load_full.png
> Image for Loading bar for game
* main_page.png
> Image for the screen at the start for the game
* ship_deploy_horiz1-5/ship_deploy_vert1-5.png
> Images for the 5 ships in both horizontal and vertical orientation for the game
* splash.png
> The sprite set for the splash animation
* SplashBack.png
> The background image for the intro splash animation
* Swinburne.png
> The swinburne logo for the intro
* SwinburneAni.png
> Sprite set for the Swinburne Animation (unused?)
* SwinGameAni.jpg
> Sprite set for the Swinburne Animation (unused?)

## Resources / Highscore
* highscore.txt
> File for storing highscores

resources info (more visible in edit)
- Resources; file that contains resources for the game
	-animations; Contains certain animation details
		-splash.txt; Contains animation details for the splash and explosion.
		-startup.txt; Contains animation details for the startup swinburne animation
	-bundles; Contains details for bundles of resources
		-FileDialog.txt; Contains details for a FileDialog which does not seem present in the game.
		-splash.txt; Contains details for the splash and explosion animations.
	-fonts; Contains font files used for the game
		-arial.ttf;
		-cour.ttf;
		-ffaccess.ttf;
		-maven_pro_regular.ttf;
		-Fonts that are used across the game for different things
	-images; Contains images used in the game
		
	-panels; Contains panels for certain aspects of the game 
		-FileDialog; details for filedialog panels (unused)
	-sounds; Contains sounds for the game to use
		-error; For error occuring
		-hit; When a ship is hit
		-horrordrone; (?)
		-lose; When the player loses
		-sink; When a ship is sunk
		-siren; !missing
		-SwinGameStart.ogg/.wav; startup sound for the game
		-watershot; When water is shot (same as sink?)
		-winner; When the player wins
	-highscores.txt; contains the highscores
	-SwinGame.icns/SwinGame.ico; The original icons for SwinGame


