
| Name                         | Description                                    |
| ---------------------------- | ---------------------------------------------- |
| `dashDir`                  | direction the dash the player performs from [[SwordStab]] |
| `dashLength`                | how far the object dashes from [[SwordStab]]       |

# Explanation
- `dashDir` this can be obvious on terrain objects (based on orientation) but I dont want the stab to be dependent on the transform, we have better control with our own defined class. Ex: designers may want enemies to have different directions you dash through either through them or up at an angle
- `dashLength` should define how far out of the object it just dashed through