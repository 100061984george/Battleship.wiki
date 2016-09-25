 ![battleship logo](wiki/battleship.jpg)

# Team & Title Details #

## Members: 

* George Lu

* Gordon Ngu

* Fong Shi Chiang

* Celina Phang

## Title: 

Battleships

---
# Overview of the Gameplay #

Battleship is a game for two players, both of the players use their strategy skills to guess where the location of opponent's ships are. The game platform is targeted on the web-based platform, whose devices can surf or connect to the  Internet. It is developed by simple graphics for a better user experience and inspiration background music.

---
# Game screens and flow #
![](wiki/gameflow.jpg)

By using the game flow above, user may know how this game actually process and it should be easy. It is quite excited when user shot the opponent's ship and get another extra chance as a reward. The less move user did, means that user is stronger than opponent.

![](wiki/637447.png)

The image above shows the basic game screen of Battleship. The white dot means player missed to hit opponent ships, but if hit them, the red dot will appear.

---
# User Interface #
## Main menu:

This screen shall contains at least two basic options which are Start option to allow user to start the game and Quit to let user exit the game. The other options may include are high scores, multiplayer mode(if exist), setting and credit. When player select the options, the clicked sound will be played. This screen will also plays background music.
![menu](wiki/menu.png)

## Game screen:	

This screen is the screen for player to interact with the program. Player plays game in this screen and the sound will be played when the ships are boomed and missed the shoots. When the player wins the game, the victory sound will be played.  Lost sound will be played when he/she lost the game.

![gamescreen](wiki/gamescreen.gif)

---

# Gameplay #
Battleship game is a guessing game whereby you will need to guess where your opponent arrange their ships and shot it. This game is played by defeating enemy's ship one by one until there are no more ships left. It is played on a board with four grids, two for each player.In 1 grid the player will arrange the ships while the other board will record the scores. 
Before the game start, each player will arrange their ships secretly on the grid either horizontally or vertically. Different type of ship has different sizes. While arranging the ships, note that the ships cannot be overlap. When the game starts, each player takes turn to target the square that want to be shot. When the player shot the ship correctly, a red cross and a notification will appear. Game ends when the squares of all the ships had been hit and sunk. This game will be more fun if you imagine that you are a commander on a ship who are going to fight the enemy's ships they meet on the sea.

## Battleship game has some game rules which must be followed. They are: 

 1. While arranging the ships, note that the ships cannot be overlap and diagonal placement is not allowed.

 2. When the game begins, the player cannot move the position of their ships again. 

 3. You must announce to your opponent that you had sunk his ship. 


---
# Assets: #
## **Picture and Sound of Battleship game**

### 1. Picture of ships
![](wiki/first.jpg)
###2. Background of battleship
![](wiki/ships.gif)
### 3. Board
![](wiki/board2.jpg)
### 4. Multiple board display in game
![](wiki/board.png)
### 5. End screen
![](wiki/endscreen.jpg)
### 6. Sound Track
- hit soundtrack
- win sound track
- lose sound track
- watershot sound track
- background music
- sink sound track

---

# List and Description of all files #
###BattleShip/src - Store the coding files of the game.

* 	/DeploymentController.VB - Controls the players actions.
* 	/DiscoveryController.VB - Handles input during the discovery phase of the game.
* 	/EndingGameController.VB - Manage the interactions at the end of a game.
* 	/GameController.VB - Control the game, manage user input, and display the current state of the game.
* 	/GameLogic.VB - Present Graphical User Interface of the game.
* 	/GameResources.VB - Load the resources of the game.
* 	/GameState.VB - Control the actions and view displayed to the player.
* 	/HighScoreController.VB - Controls displaying and collecting high score data.
* 	/MenuController.VB - handles the drawing and user interactions from the menus in the game.
* 	/UtilityFunctions.VB - handles the actions of the mouse.

###BattleShip/src/Model

* 		/AIHardPlayer.VB -  store the data in the hard AI
*		/AIMediumPlayer.VB - store data in the medium AI
*		/AIOption.VB - menu bar which contain easy, medium and hard 
*		/AIPlayer.VB -  use to generate coordinates and shoot at tile
*		/AttackResult.VB - contain result after shoot
*		/BattleShipsGame.VB - contain the process of game
*		/Direction.VB - it is the two button
*		/ISeaGrid.VB - display the board of game
*		/Player.VB - Player can control the board which is attack or miss.
*		/ResultOfAttack.VB - contain result of attack
*		/SeaGrid.VB - display the result when the ship is deployed
*		/SeaGridAdapter.VB - Let user to change in a sea grid tile
*		/Ship.VB - contain the ship's details
*		/ShipName.VB - display the ship name
*		/Tile.VB - location on the grid
*		/TileView.VB - contain the value that are visible for the given tile

---

# Report on functional issue of game #
* Before user started the game, user need to arrange the ship's position by using the button to set the position, but the buttons have the problem on getting the x and y position.
* When user plays the game, user doesn't have option to go back or quit to main menu.
* When user changes the position on ship, the message displayed below the board is doesn't working.
* It can press the random button to change the position the ship only but cannot allow user to change their own position.
* When user win or lose the game, the system will suddenly not responding and after it shows the score of the game.

---

# Report of VB coding standards# 

Visual Basic is a simple coding language. Follow the VB coding standards, it helps to save valuable time 
and make the code readable for other people, including non-programmer people.

* Use _Property_ to get and set procedure. User retrieves the property's value by get procedure 
and store value by set procedure.
* _Public sub_ refers to a public sub which can be used by all other VB form.
* _Private sub_ refers to a privae sub which can only be used within one single VB form.
* _Enum_ helps to store the data which are remain unchanged and logically related to each other. It helps to
save valuable time in a way to reduce error occurs, simple coding for changing it easily in the future.
* _Variable_ includes Local and Member variables and shared and Instance variables. There are various type of variables too, different data type are chosen by different variables.

---

# Identify the code and resources which not been used #

* Resources/images/SwinGameAni.png
* Resources/fonts/maven_pro_regular.ttf
* Resources/images/fdFile.png
* Resources/images/fdFolder.png
* Resources/images/FileDialog_Background.png
* Resources/images/FileDialog_Active.png
* Resources/images/FileDialog_Inactive.png
* Resources/images/Scroll.png
* Resources/images/Scroll_Small.png
* Resources/src/GameResources.vb - 
 Private Sub LoadSounds()
        **NewSound("Siren", "siren.wav")**
    End Sub

---

# New Features #
* Able to change background picture
* Add in more types of ships
* First shot on the ship can get double points
* Player who gets one time streak can get more points than usual
* Points collected can be use to buy equipment. For example, equipment which has the function of providing sneak peak / tips of the location of the enemy's boat can be provided in the store. 