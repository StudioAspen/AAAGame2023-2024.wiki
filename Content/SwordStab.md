

| Name                         | Description                                    |
| ---------------------------- | ---------------------------------------------- |
| `dashSpeed`                  | arbitrary number on how fast the object dashes |
| `OnStabStart`                | event triggered at the start of the stab       |
| `OnStabEnd`                  | event triggered at the end of the stab         |
| `StartStab()`                | starting the stab ability                      |
| `StabContact()`    | game object dashes in given direction          |
| `InteruptStab()` | interupts dash which                           |

# Explanation
- `dashSpeed` is a single variable because the length of the dash is based on the length of the object you are dashing through so a single variable will make each dash consistent
- `StartStab()` is used to intiate the stab and anything it needs to do, like starting the stab animation
- `StabContact()` is used to actually perform the effects of the stab once the hitbox finds its target
	- should use `TryFindComponent<>()` to find the [[Killable]] or [[Stabable]] and apply the intended effects
- `InteruptStab()` see [[Dash]], the `InteruptDash(bool canDash)` and this has the same reason for existing