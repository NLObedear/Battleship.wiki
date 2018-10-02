# Bugs Fixed
## A list of bugs that were successfully fixed within the code.
> Derek Roser
 - Fixed a bug where deploying ships were incorrectly offset from the mouse
 - Fixed a bug where the rotate ship buttons weren't interactive
 - fixed a bug where the high-scores did not save
 - Added Win & Lose sound effects

# Bug List
## A list of all the bugs that were found inside the code that was given to our group. 
Each bug will be delegated here with the group members name and student ID, when the bug is being worked on or complete update the Trello board.

**Testing Observations (some of them aren't bugs but more about things that were noticed.) **

- Reference- enemies = you (?) 'AI destroyed enemy ship' -> 'AI destroyed your* ship?'
- --WINNER-- message; YOU LOSE! message;
- Explosion asset not used
- Splash asset not used
- No SwinAni asset use
- FileDialog Assets not used
- Easy -> Medium (no discernable difficulty spike)
- Hard is more difficult (apparently)
- Freezes when win (?)
- Does not save scores after the game is rerun; highscores are stored in .txt
- Scores not shown when lost- intentional?
- FPS bar is not within view
- FPS is either not accurate or too fast-
- Is the player supposed to get free turn when a hit is made
- The directional buttons seems to not be working
- Placing the ships is offset from the mouse position
- Namebox after complete only fits 2 letters that are visible, 1 is invisible once the 3rd letter is typed

## **Fixing Comments Found**
> No TODO, BUG, FIXME comments were found within SRC.

## **Conversion Errors**
> - Error found specifically in C# Code associated with the Sea Grid.
> - Issue seems to be related to being unable to identify coordinates or accepts values into a method, possibly a result of using the deprecated methods used in SwinGame, or the fact that a foreign library is being used that the converter could not interpret properly and therefore could not convert the methods used by SwinGame properly.
> - Specifically in SeaGrid.vb, when trying to convert the program using **http://converter.telerik.com/**, which was then attempted to be fixed manually. 
> - In addition to this, multiple bugs were found throughout the code, likely caused by the inaccuracy of an online converter failing to interpret functions from SwinGame libraries.
> - The online-converted C# code was unable to be used, and was then abandoned for a working C# version provided by the tutor.
