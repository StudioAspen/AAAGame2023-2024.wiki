
| Name                    | Description                     |
| ----------------------- | ------------------------------- |
| `spd`                   | how fast the object moves       |
| `jumpHeight`            | how high the object jumps       |
| `Jump()`                | makes the game object jump      |
| `ResetJump()`           | allows the object to jump again |
| `Move(Vector3 direction)` | moves the game object in the direction given                               |

# Explanation
- We have a `ResetJump()` cause other abilities can reset the jump mid air
- The `Move(Vector3 direction)` has a parameter because the player input is going to give it a direction relative to the camera perspective 