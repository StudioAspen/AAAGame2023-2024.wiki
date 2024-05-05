# Overview 
- Essentially the same behavior as the flick enemy, with a few differences
	- the object is no longer destroyed when the player jump off of it
	- the object does not spawn blood orbs when the player jump off of it
	- the **direction** the player is launched is determined by a child object instead of player input direction
- NOTE: the horizontal and vertical force are still determined in the `FlickAction` script on the player