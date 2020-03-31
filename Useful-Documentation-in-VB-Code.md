DeploymentController.vb: 
- DeploymentController: The DeploymentController controls the players' actions during the deployment phase. 
- HandleDeploymentInput(): Handles user input for the Deployment phase of the game. Involves selecting the ships, 
  deploying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment.
- DoDeployClick(): The user has clicked somewhere on the screen, check if it is a deployment and deploy the current ship 
  if that is the case. If the click is in the grid it deploys to the selected location with the indicated direction.
- DrawDeployment(): Draws the deployment screen showing the field and the ships that the player can deploy.
- GetShipMouseIsOver(): Gets the ship that the mouse is currently over in the selection panel. It returns the selected 
  ship or none.
DiscoveryController.vb:  
- DiscoveryController: The battle phase is handled by the DiscoveryController.
- HandleDiscoveryInput(): Handles input during the discovery phase of the game. It escapes opens the game menu. Clicking 
  the mouse will attack a location.
- DoAttack(): Attack the location that the mouse is over.
  EndingGameController.vb: 
- EndingGameController: The EndingGameController is responsible for managing the interactions at the end of a game.
- DrawEndOfGame(): Draw the end of the game screen, shows the win/lose the state.
- HandleEndOfGameInput(): Handle the input at the end of the game. Any interaction will result in it reading in the 
  highsSwinGame.
GameController.vb: 
- GameController: The GameController is responsible for controlling the game, managing user input, and displaying the 
  current state of the game.
- CurrentState(): Returns the current state of the game, indicating which screen is currently being used. Its value is the 
  current state. It returns the current state.
- HumanPlayer(): Returns the human player. Its value is the human player. It returns the human player.
- GameController: The GameController is responsible for controlling the game, managing user input, and displaying the 
  current state of the game.
- CurrentState(): Returns the current state of the game, indicating which screen is currently being used. Its value is the 
  current state. It returns the current state.
- HumanPlayer(): Returns the human player. Its value is the human player. It returns the human player.
  GameLogic.vb: 
- GameFont(ByVal font As String): Gets a Font Loaded in the Resources. Parameter "font" receives Name of Font. It returns 
  the Font Loaded with this Name.
- GameImage(ByVal image As String): Gets an Image loaded in the Resources. Parameter "image" receives Name of image. It 
  returns the image loaded with this name.
- GameSound(ByVal sound As String): Gets a sound loaded in the Resources. Parameter "sound" receives Name of sound. It returns the sound with this name.
