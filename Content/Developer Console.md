# Requirements
- The console should exist be **in game** because I want to be able to use this after building the game and run tests in a build
- This should be usable in any scene
- Press "~" to open the console and "enter" to submit the command
- When the console is open it disables the player input, mouse clicking and keyboard movement
	- (we may pause the whole game here but I wanna think about the implementation)
# Commands
- Toggle making the player unkillable/killable
- Kill the player
- Restart the scene
- Spawning prefabs given the name (used for enemies)
- change scene given the name of the scene
- displaying a list of all scenes you can change to, sorted alphabetically
# Design Requirements
- Make sure this is decoupled with our game, in other words, dev controls should be easily removable from our game without causing any issue when we build a release version
- This **shouldn't create a dependency**, which means for designers and other programmers shouldn't have to do anything to get the developer console working in a scene (like put down a specific game object or write the scene name somewhere)
	- I believe the `Singleton` design pattern should work, see [[Audio Manager]] for some resources and how is currently implemented in our game Audio Manager