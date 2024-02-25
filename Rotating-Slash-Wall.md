(Written By: Wiktor K.)
# Summary
- Works the same as a regular slash wall, except that only one side of the wall is slashable, and the player can shoot the wall on either side with an energy blast to make it rotate and reveal it’s opposite side

# Specifics
- The slashable side of the wall is determined by the forward facing side, or the side with a blue arrow sticking out when using the Move Tool (as depicted in the image)

- When the player shoots the wall with an energy blast on either side, it rotates 180° clockwise along the Y-axis, flipping over to reveal the opposite side to the player. It will not rotate back unless the player shoots it again.

- The speed at which it rotates can be altered with the “Rotation Smoothness” variable, found in the objects inspector under the “Rotating Slash Walls” script. Lower numbers make it rotate slower, higher numbers make it rotate faster.

- You can freely change the scales and rotation of the object and it won’t affect its functionality

- Bare caution when attempting to make the wall thinner by lowering its Z-Scale. If the wall is too thin, it can create scenarios where the Player’s Slash hitbox will completely miss the wall if they are hugging against it. Attempts to make the wall thinner should be tested with the player slashing while right up against the wall to ensure it’s not too thin to cause this.

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/50d90800-6a3f-43d9-8bc9-9d2289d8a1ba)