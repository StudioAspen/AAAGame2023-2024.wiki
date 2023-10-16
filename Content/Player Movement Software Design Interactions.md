# Note
- I tried to only detail things that we're not obvious
# Player Movement and Input
- Separating the player input and the actual movement mechanics to make the player controls easier to control
- All the movement mechanics influence movement through the ridgidbody because I want to use the Unity Physics system until we need something better

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/1d318fdc-dc57-4ae2-9f5d-8f87b747390e)

## Classes
- [[Movement]]
- [[Dash]]
- [[SwordStab]]
- [[SwordSlash]]
- [[PlayerInput]]
# Player Movement and Combat
- There is a difference between `Stabable`/`Slashable` and `Killable`
- `Stabable`/`Slashable` are objects that can be hit and then the player does the movement ability (the dash through and slide across the surface)
- `Killable` are things that can die
- Some things are `Killable` and not `Stabable`/`Slashable` vise versa
- The `Stabable`/`Slashable` only contains variables because it is on the environment and the movement scripts are going to perform the actual action 
- EX: 
	- Wall = Slashable, not Killable
	- Enemy = Killable, not Slashable
	- Enemy you can 1 shot = Killable and Stabable?

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/38085cb2-1031-412a-b056-5e27df9fc955)

## Classes
- [[Killable]]
- [[Stabable]]
- [[Slashable]]
# Player Movement and Blood Thirst Boost
- The `BloodThirst` will apply any speed boost to the `MovementModification` 
- I separated the the `MovementModification` into a different script (despite it just being a single variable) because it serves a different purpose than the `BloodThirst`

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/eae32a58-6517-496e-816d-324a86f5d5dc)

## Classes
- [[BloodThirst]]