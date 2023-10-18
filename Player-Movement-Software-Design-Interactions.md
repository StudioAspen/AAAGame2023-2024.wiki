# Note
- I tried to only detail things that we're not obvious
# Player Movement and Input
- Separating the player input and the actual movement mechanics to make the player controls easier to control
- All the movement mechanics influence movement through the ridgidbody because I want to use the Unity Physics system until we need something better

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/938806f9-77b8-4e71-9a6b-63de22283f79)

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

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/aa6e0b03-47c3-4675-93f3-28192ae7358a)

## Classes
- [[Killable]]
- [[Stabable]]
- [[Slashable]]
# Player Movement and Blood Thirst Boost
- The `BloodThirst` will apply any speed boost to the `MovementModification` 
- I separated the the `MovementModification` into a different script (despite it just being a single variable) because it serves a different purpose than the `BloodThirst`

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/b72c57e0-7374-4d42-9aa7-b963c5b43e74)

## Classes
- [[BloodThirst]]
- [[MovementModification]]