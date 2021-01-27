List of classes and description Submitted. Find all the common ones that are necessary. Define what they will do and what they will be actually NAMED.

***
*  GameController: Handles the high-level control of the game such as player interaction with menus and transitioning between levels

* Frog Class: Holds functions and data for each individual frog that can be modified based on where they are located in the game world.

* Player Class: Gives the player model movement and holds data pertaining to what has been collected, statistics, etc..

* RhythmController: A class that can handle the pop-up game that plays when a player attempts to charm a frog

***
* Frog class (inherited)
* Specific frog class (inherits from frog class) (multiple)
* Toolbar class (manages window of available frogs)
* Toolbar frog class
  *  Handles the drag-and-drop usage of frogs, calling upon the specific frog class to
* determine the effect
*  Calls upon any animations or visual effects while sitting in the toolbar or while
* clicked on.
* Scene manager class (manages scenes)
* Game manager class
  *  Keeps track of acquired frogs and other statistics
  *  Used for communication and management of classes.
* Camera positioning class
*  Responsible for managing the camera when switching between locations
* Location class
*  Activates activity/minigame classes
*  Handles any other location-specific things such as performing visual effects
* Specific activity/minigame class (multiple)
  *  Examples: fishing activity class, rhythm activity class, memory activity class
* Visual effects class
  *  Handles things such as particle effects and sprite/material color changes.
* Breeding class
 *  Manages breeding
* Notebook class
 *  Manages the notebook which records information about the frogs
* Planner class
 *  Manages the planner for day to day tasks
* Main menu class
* Audio manager class

***
* Frog
* Rhythm Game
* Instrument
* Journal
* Island Customization
* Player/Camera Movement
* Game Manager
* Audio Manager

***
* Game Manager – Control game logic and events globally.  Main loop will be conducted here.
* SceneManager – Manages each scene and scene transitions.
* Player – Main player class to control player’s stats.
* InputController – Manage player inputs.  Can be extended for portability to different controller schemes.
* BaseFrog – A dedicated base class with the default functionality for all frogs.  This approach is preferable over implementing each frog variation from an interface, as the implemented classes would share a lot of the same code.  The BaseFrog will contain the frog species stats: type, difficulty, rarity (spawn rate), habitat, etc.
* Frog (Multiple) – For species that require additional functionality unique to it, we can override or extend properties/methods of the BaseFrog class.  Relevant for special abilities.
* FrogSpawner – Spawn frogs in different areas based on habitat, spawn rate, and any special spawning conditions.
* PlayerJournal – Management system for recording discovered frogs.  Needs to update upon discovery and support navigation.
* PlayerPlanner – Should show player stats.  Perhaps combine with Journal into one class?
* Tools – Multiple classes for different tools.  Fishing rod, flute, etc.  Should be upgradable to provide buffs.
* Clickable – If the game is click based, a class to highlight clickable objects.
* Building – Multiple classes for different buildings the player can build.
* Inventory – Classes to support the player inventory system with navigation.
* BuildShop – The system that handles the player’s constructions and upgrades

***
* FrogManager- the basic class for frog’s AI. Manage the frogs’ behavior in the Scene.
* RhythmController- the main class to check the rhythm is right or not and set triggers to
* active the events.
* TextManager- the class for loading the texts in scene. (if it is multiple langrage game.)
* UI- the setting of the UI. It also updates the UI by checking the game status. (including
* the credits in the end of the game.)
* SceneManager- the basic function of events. It is managing the mini games for get
* objects or frogs in the scenes. It is also limiting the frogs that shows in the scene.
* (defined for different game levels.)
* IslandGenerator - A island procedure generator (if necessary).
* PlayerManager- Camera Movement, Player actions/animations (if necessary), the
* frogs that player unlocks. (for checking the access to scenes or events). Other triggers
* from player (for interact with the objects in scene.)
* GameManager- the main class to load events or scenes that triggered by player.
* Update the scene and game status.
* Audio Manager- Managing the audio to play sounds for the player to play rhythm.

***
* Scene Manager - identifies what scene the player is in, lets the classes know
* Game Manager - in charge of the game process loop, communicates with necessary managers and classes about it 
* Player - receives input for player movement from designated controls, can interact with the environment
* Frog - holds all the basic functionalities of a frog (unique song/dialogue, jumping, prompting the rhythm game, etc.)
* Rhythm Game Manager - loads the song, loads the patterns based upon difficulty
* Flute - receives input from the player for notes while playing the rhythm game, in charge of unlocking notes when upgraded
* Collection/Inventory - makes "collected" item available to the player to view, "unlocks" pages in the research journal, otherwise keeps others locked until player has met requirements