# Requirements
- The console should exist be **in game** because I want to be able to use this after building the game and run tests in a build
- Press "enter" to open the console and enter to submit the command
- When the console is open it disables the player input (we may pause the whole game here but I wanna think about the implementation)
# Commands
- Toggle making the player unkillable/killable
- Kill the player
- Restart the scene
- Spawning prefabs given the name (used for enemies)
- change scene given the name of the scene
# Design Requirements
- Make sure this is decoupled with our game, in other words, dev controls should be easily removable from our game without causing any issue when we build a release version