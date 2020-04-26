This page covers the files within the application folder and provides a brief description of the purpose of each. 

## Src (Folder) 

Is the folder where the source files for the project are located. 

## Within the Src Folder

### DeploymentController.vb

This file controls the player's input during the deployment phase

Involves selecting the ships, deloying ships, changing the direction of the ships to add, randomising deployment, end then ending deployment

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


## Model (Folder)

### AIHardPlayer.vb



