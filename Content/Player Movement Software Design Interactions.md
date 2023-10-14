# Player Movement and Input
- Separating the player input and the actual movement mechanics to make the player controls easier to control
- All the movement mechanics influence movement through the ridgidbody because I want to use the Unity Physics system until we need something better

| Name                                              | Description                                                                   |
| ------------------------------------------------- | ----------------------------------------------------------------------------- |
| `OnDashStart()`/`OnStabStart()`/`OnSlashStart()` | Used to inform the player input, so it can disable itself during the movement |
|                     `OnDashEnd()`/`OnStabStart()`/`OnSlashStart()`                              |     Used to inform the player input the movement is completed                                                                          |

# Player Movement and Combat
# Player Movement and Blood Thirst Boost
