- These are objects in the world that the player collide with to set a respawn point once the player dies
- Checkpoints **have an order to them** which means the player will always respawn at the furthest checkpoint they have reached, and the player can skip checkpoints and reach a further one, activating all previous ones (blue is the furthest checkpoint and cyan are the previously activated ones)
![Pasted image 20240219193505](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/c5911ec4-55e6-4b1b-8e74-28a43ef78742)
- **The order is determined by the order of the checkpoints in the object hierarchy under the checkpoint manager**
![Pasted image 20240219193203](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/7134536c-2456-4331-a382-f6262d519563)

- The `CheckpointManager` prefab only has a single checkpoint child so if you want to use more copy and paste them **IN ONLY YOUR SCENE, DO NOT OVERRIDE THE PREFAB**