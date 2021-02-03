This document will contain outlines with quick one sentence descriptions of classes and the variables and functions that other classes should expect to be accessible.

## SceneHandler
Wrapper over Unity's SceneManager to allow easy transitions
* Variables
* * Areas
Enum of our valid areas the player can enter to be loaded
* Methods
* * LoadArea
Takes a value of the Areas and loads that level
* * ReturnToMainMenu
Exits to main menu

## LevelController
Manage level specific data, such as the list of frogs
* Variables
* * Frogs
List of frogs for reference by other classes
* Methods
* * CullFrogList
Remove frogs based on what frogs are caught

## PlayerController
Direct Control of the Player (movement and other player input processing)
* Methods
* * MovePlayer
Moves the player to a location

## PlayerPrefs
Data storage for saved player data
* Variables
* * CaughtFrogs
Frogs the player has obtained
* * AvailableActions
List of available tools, upgrades, etc. the player has available for interaction
* * Items
List of items the player has

## UIController
Master Controller for the game UI
* Methods
* * Pause
Pulls up the UI for the Pause Menu

## AudioController
Plays sounds on request
* Methods
* * PlaySound
Is passed a string to play specific sounds from the generic Source
* * PlaySoundCustom
Is passed an audio source to play sounds from another location

## RhythmController
Runs the rhythm games, publicly allowing starts and stops
* Methods
* * StartRhythmGame
Takes a Frog as input to begin a rhythm game
* * StopRhythmGame
Stops an in progress rhythm game 

