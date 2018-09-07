The user interface will consist of:
* Splash Screen
* Main Menu
* Gameview
* High-score screen
* Winning Screen
* HUD (?); current score, ships sunk/remaining, turns etc.
* (possibly) mini-grid displaying the enemy grid and hits/misses

### Splash Screen
* Graphical Elements:
> Title over ocean as the game loads

### Main Menu
* Graphical Elements
> Menu buttons displayed at the bottom of the screen in a line.
* Play
> Go to the deploy screen to place ships before the game begins.
* Setup
> Select a difficulty to orientate how well the AI will play.
* Scores
> Show a list of highscores from previous players.
* Quit
> Exit the game.
### Deployment
* Graphical Elements
> Each ship is shown on the left, and are highlighted when selected. When selected, this ship can be placed anywhere on the grid on it's left, as long as it fits in, and there is not another ship taking up it's spot. The number of spaces the ships take up are visually represented by a yellow square where their images are shown. 
* Orientate Horizontal
> Orientates the selected ship to be horizontal.
* Orientate Vertical
> Orientate the selected ship to be vertical.
* Randomise Placement
> Randomise all the ships' placement.
* Play
> Begin playing with the AI.

### Gameview
* HUD
> * Shots: Shows how many shots have been taken.
> * Hits: Shows how many successful shots have hit a ship.
> * Splashes: Shows how many unsuccessful shots have not hit a ship.
* Minimap
> Displays a graphical view of your own ships and which spaces have been hit or missed.
* Sea Grid
> The grid where your opponent's ships will reside and where you will be clicking specific coordinates to shoot.

### Shots
* Hit
> Graphically shown as a red square.
* Miss/Splash
> Graphically shown as a blue square.

### High-score
* Graphical Elements
> A row of white text- with the title of 'High Scores', displaying scores in a format of:
> * no. | Name | Score

### Winning Screen
* Graphical Elements
> Large banner across game screen displaying to the user whether the lost or won


### Other
* FPS Counter
> Shows the current frames per second the game is performing.
> * **Is inaccurate**
> * **Is constant / Stuck**
> * to be removed?