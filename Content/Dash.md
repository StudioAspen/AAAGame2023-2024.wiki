
| Name                      | Description                              |
| ------------------------- | ---------------------------------------- |
| `OnDashStart`             | event triggered at the start of the dash |
| `OnDashEnd`               | event triggered at the end of the dash   |
| `dashDuration`            | how long the dash is                     |
| `dashDistance`            | how far the dash goes                    |
| `Dash(Vector3 direction)` | game object dashes in given direction    |
| `ResetDash()`             | resets the dash, so the object can dash  |
| `InteruptDash(bool canDash)`          | interrupts dash which can either give the object the dash back or not                                         |

# Explanation
- `OnDashStart` and `OnDashEnd` are used to inform the [[PlayerInput]] the player is in the middle of a movement
- `ResetDash()`Is needed since some abilities can give the player another dash mid-air
- `InteruptDash(bool canDash)` Ending the movement without delay. Ending the dash normally might have some recovery frames before the player gains control back. Also, we want the option of giving the dash back or not because if you are hit mid dash we want to interrupt it but not give the dash back. In the situation we want to give the dash back is when the player is performing combination moves (currently **not** defined in detail by design):
	- By pressing the Dash button + Stab button at the same time it will perform a new move. To maintain responsiveness we want the Dash to be immediately started when the button is pressed, but if the player presses the Stab button within the window of time to perform the combination move we can interrupt the dash and perform the combination move. Vise versa if the Stab button was pressed first