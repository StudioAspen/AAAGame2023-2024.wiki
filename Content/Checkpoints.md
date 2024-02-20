- These are objects in the world that the player collide with to set a respawn point once the player dies
- Checkpoints **have an order to them** which means the player will always respawn at the furthest checkpoint they have reached, and the player can skip checkpoints and reach a further one, activating all previous ones (blue is the furthest checkpoint and cyan are the previously activated ones)
![[Pasted image 20240219193505.png]]

**The order is determined by the order of the checkpoints in the object hierarchy under the checkpoint manager**
![[Pasted image 20240219193203.png]]
- The `CheckpointManager` prefab only has a single checkpoint child so if you want to use more copy and paste them **IN ONLY YOUR SCENE, DO NOT OVERRIDE THE PREFAB**