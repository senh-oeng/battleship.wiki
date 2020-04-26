This page covers the files within the application folder and provides a brief description of the purpose of each. 

## Src (Folder) 

Is the folder where the source files for the project are located. 

## Within the Src Folder

### DeploymentController.vb

This file controls the player's input during the deployment phase

Involves selecting the ships, deploying ships, changing the direction of the ships to add, randomising deployment, end then ending the deployment phase

### DiscoveryController.vb

This file contains the code which controls the game during the battle phase

This controls player input such as clicking mouse (attack location) and the escape button (Opens game menu)

### EndingGameController.vb

This file involves the interactions that are present when the game ends and is responsible for drawing the end of the game screen - Displaying winner/loser

### GameController.vb

The game controller is responsible for controlling the game, managing user input and displaying the state of the game in at that moment

### GameLogic.vb

This file draws the game's window, loads the resources needed and loops through until the game window is closed

### GameResource.vb

This file contains all of the resources needed by the game. The file loads required resources such as fonts, images, and audio

### GameState.vb

This file contains the enum that allows other files to control the actions and screens that are displayed to the player/s

### HighScoreController.vb 

This file contains the code which stores high scores. The stored data includes the name and scores of the top players which is saved to a file

### MenuController.vb

This file handles the drawing and user interactions from the menus in the game. This involves handling the player's input while in each menu. 

### UtilityFunctions.vb

This file contains the method needed to interact with and detect mouse input.

## Model (Folder)

Contains files the files that directly interact and relate to certain objects of the game

### AIHardPlayer.vb

This file is a child class of the AIPlayer and contains the code to create an AIPlayer with the hard difficulty

### AIMediumPlayer.vb

This file is a child class of the AIPlayer and contains the code to create an AIPlayer with the medium difficulty

### AIOption.vb

This file contains an enum that holds the values of the AI Difficulty

### AIPlayer.vb

This file contains the code to create and play against an AI player. This computer-generated player contains the functionality to deploy ships at a random location and generate the coordinates needed to shoot at tiles

### AttackResult.vb

This file contains the code required in the game when an attack has been made. Whether ships are involved or not and outputs the desired result

### BattleShipsGame.vb

This file contains a huge portion of the game. It controls adding two players to the game and makes sure that both players have deployed all their ships before beginning the game. This file also contains the functionality of detecting when a player's ship has been destroyed

### Direction.vb

An enum files that contains the options for the direction that ships can possibly be facing

### ISeaGrid.vb 

This file contains the interface, which is the grid that player's will use to attack their opponent

### Player.vb 

This file includes a _PlayerGrid, and an _EnemyGrid. This allows players to see their grid and the enemies, it can also check if all ships are deployed and if all ships are destroyed

### ResultOfAttack.vb

This file contains all the different outcomes involved as a result of attacks

### SeaGrid.vb 

A read-only grid which is viewable via the ISeaGrid interface. This file is the grid upon which the player deploys their ships.

### SeaGridAdapter.vb

This file contains the functionality to update the grid when a ship is either removed or deployed. As a result, either a ship tile or sea tile is incorporated into the grid

### Ship.vb

This file contains all the information and code needed to create the different types of ship objects

It is able to add tiles, remove, hits taken and if it is deployed and destroyed

### ShipName.vb

This file contains the names of each ship object

### Tile.vb

This file contains the code for a tile to know its location on the grid, if it is a ship and if it had been shot before

### TileView.vb

This file contains the values that are given for a tile that is visible

