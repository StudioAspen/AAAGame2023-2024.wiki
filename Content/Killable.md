
| Name                       | Description                              |
| -------------------------- | ---------------------------------------- |
| `maxHp`                    | maximum amount of hp this object has     |
| `currentHp`                | current hp the object has                |
| `OnDie`                    | event triggers when the object dies      |
| `OnTakeDamage`             | event triggeres when object takes damage |
| `TakeDamage(float amount)` | amount of damage the object takes        |
| `Die()`                    | triggers death for th eobject            |

# Explanation
- `OnDie` this allows this component to be flexible where the any other component can add the death logic to this, like player input disabling itself when the player dies or enemy 
- `OnTakeDamage` also makes it flexible but mostly used for health UI to let it know the hp value has changed instead of trying to check it every update