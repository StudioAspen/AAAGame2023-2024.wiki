
| Name                      | Description                                                      |
| ------------------------- | ---------------------------------------------------------------- |
| `bloodThirstThreshold`    | how low the blood needs to drop for the                          |
| `maxBlood`                | the max amount of blood the sword can hold normally              |
| `currentBlood`            | current amount of blood in the sword                             |
| `bloodMaxForBoost`        | how high **over the `maxBlood`** you get the max amount of boost |
| `OnBloodChange`         | event triggered when the blood amount changes                    |
| `GainBlood(float amount)` | sword gain blood                                                                 |


# Explanation
- `OnBloodChange` can be used to inform the UI so it doesnt have to update every frame