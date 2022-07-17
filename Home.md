# Welcome to the gc wiki!

Here is a quick breakdown of the design 

* The app starts in view/Start.java at 
  * the entry point is onCreate() and it sets up the global variables, various button bindings, including the the view of the galaxy called GalaxyView
    * GalaxyView contains:
      * a 2D array of Sector objects, representing the galaxy. A Sector can optionally have a System (e.g. a planet) and can have 0 or more ships.
      * code to draw a grid on the screen showing a subset of the galaxy, which you can pan around using your finger
  * contains handlers that are called when the app is suspended to background, when it is reopened, or when the back button is pressed
  * contains methods to show popups, such as turn menus, information when the game is over, or indication when a battle occurs
  * contains a turn processor
    * The TurnProcessor class is called whenever the user presses the End turn button. 
    * `computeAiTurns()` lets the AI create a list of outstanding orders  
    * `processTurn()` looks at a list of outstanding orders that both players have made in the turn. 
    * For each order, the TurnProcessor looks at the changes made. 
      * updateBuildQueues: It advances the build queue, where a user requests for ships to be built. If a new ship has been finished, the turn processor makes its appear in the sector it was built in. 
      * processPendingMoves: If a ship is to be moved, the TurnProcessor will remove the ship from           
      its current Sector and move it to its destination Sector. 
      * processConflicts: If there are ships from different players in the same sector at the same time, then a battle event is raised. The battle event is returned to the Start class so that it can produce a popup 
      * detectWinCondition: checks if any player has won
      * updatePlayerVisibility


Javadoc documentation here: https://chorhatarahuduketuri.github.io/gc/docs/index.html

Other pages: 
https://github.com/yurigotskoff/gc/wiki/Roadmap (old)