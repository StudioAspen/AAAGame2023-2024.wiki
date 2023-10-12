# Note
- we have not been given specific behavior from the design team but I've decided to outline some basic behavior for the sake of an objective while learning
# Requirements (temp)
-  patrol (one of these)
	- through a list of points
	- randomly within an area
- chasing the player once the player is within range
- stop chasing the player once they are out of range (the de-aggro range should be larger than the aggro range)
- attacking the player

# Design
- I was loose with the design, I recommended the behavior tree just because it was one of the major methods for AI and scales better than state machines so the more complex behavior of the enemy is better for behavior trees