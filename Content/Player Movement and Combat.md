# Requirements
## Player Movement
- 3d movement on a flat surface and incline like stairs
- movement should be relative to the camera perspective
## Jump
- player presses a button and the player character jumps up
- only allowed one jump, gains the jump back when touching the ground
## Dash
- player presses a button and the player dashing in the **direction the player is holding on the stick**
- the stick direction is relative to the camera perspective
- if the player is not holding a direction, dash in the **direction the player is facing**
- the dash is in the horizontal direction or parallel to the ground 
- only allowed one dash, gains the dash back when touching the ground
## Stab
- player presses a button and the player character stabs in the **direction they are facing**
- when hitting something stabable the player will dash through it
- after the dash you gain a jump and dash if you used it previously
- the orientation of the dash is based on the object
- after successfully stabbing something you gain some blood for [[Demon Sword and Blood Mechanics]] 
## Slash
- player presses a button and the player character slash in the **direction they are facing**
- when hitting something slashable the sword will slash across the object surface, dragging the player character along
- once you reach the end of the surface you automatically jump
- once you reach the end of the surface you also gain a jump and dash if you have used either one
- the orientation of the dash is based on the object
- after successfully slashing something you gain some blood for [[Demon Sword and Blood Mechanics]] 
## Downward Slash
- while in the air, holding down stab button will perform this action
- the player points the sword downwards and starts accelerating downward 
- this continues until the player strikes ground or an interactable [[Terrain Features]]