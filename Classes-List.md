List of classes and description 

* - GameController: Handles the high-level control of the game such as player interaction with menus and transitioning between levels

* - Frog Class: Holds functions and data for each individual frog that can be modified based on where they are located in the game world.

* - Player Class: Gives the player model movement and holds data pertaining to what has been collected, statistics, etc..

* - RhythmController: A class that can handle the pop-up game that plays when a player attempts to charm a frog

***
* Frog class (inherited)
* ● Specific frog class (inherits from frog class) (multiple)
* ● Toolbar class (manages window of available frogs)
* ● Toolbar frog class
* * ○ Handles the drag-and-drop usage of frogs, calling upon the specific frog class to
* determine the effect
* ○ Calls upon any animations or visual effects while sitting in the toolbar or while
* clicked on.
* ● Scene manager class (manages scenes)
* ● Game manager class
* ○ Keeps track of acquired frogs and other statistics
* ○ Used for communication and management of classes.
* ● Camera positioning class
* ○ Responsible for managing the camera when switching between locations
* ● Location class
* ○ Activates activity/minigame classes
* ○ Handles any other location-specific things such as performing visual effects
* ● Specific activity/minigame class (multiple)
* ○ Examples: fishing activity class, rhythm activity class, memory activity class
* ● Visual effects class
* ○ Handles things such as particle effects and sprite/material color changes.
* ● Breeding class
* ○ Manages breeding
* ● Notebook class
* ○ Manages the notebook which records information about the frogs
* ● Planner class
* ○ Manages the planner for day to day tasks
* ● Main menu class
* ● Audio manager class