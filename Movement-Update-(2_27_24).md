# Additions
- Slashable Wall, Rotating Slash Wall, Stababe Cube (all versions that give and dont give blood)
# Summary of Action System
- Basically, everything the player is doing is an *Action* and they **can only do one action at a time**, the only exceptions are the ones that are continuous input (walking around) or instantaneous action (energy blast and jumping). Players can start actions with inputs and other actions can start their own action, and can be interrupted at any time in code. With this new system some things are now adjustable actions:
	- DashThrough Action: after stabbing the stabable cube you will dash through it
	- Slide Action: after slashing the slideable wall you will slide across it
- For technical detail see: https://docs.google.com/presentation/d/1AGqvUJPCXnRYp5U5f8y2MKSMU32x4upnf44KOCaZUlE/edit#slide=id.g2bedee13cb3_0_13
# Visuals Clarity for Testing
- I added some color and small animation changes for just for testing
	- When the player inputs a dash the player is blue, Stab Dash and Slash Dash player is red
	- Slashing is now different from stabbing (the sword is just angled a little when slashing)
# Momentum Solution
- My solution for adding momentum is by having the player speed factor into how fast they perform actions (like dashing or sliding) and keeping that speed at the end of an action. The action speed is **ADDED** to the players speed at the start of the action and is used for the action. The intention here was that the player needs to perform actions interacting with the environment to build up speed and they cant do it on their own because dashing has a cooldown preventing the ability to build up speed alone.
	- For the following action they have the player speed added based on the **alignment of the input direction vs player velocity** (ex: if you are moving north and dash north the velocity adds, but if you are dashing south player velocity is not factored)
		- For Dash, Stab/Slash Dash, only the horizontal component of the player speed is used
		- For Downward Stab, only the downward speed
	- The others just use raw speed because (my design intent) is having the environment change in direction while player inputs have the player focus on moving faster
	- There is also a **initial speed factor** that multiplies the player velocity that's factored
- There is also a bonus exit speed which will be added to the player velocity at the end of the action, **on top of the player speed and action speed combination**
- Note, the Slide Action the exit speed is influenced by player input, adding speed horizontally in addition to the jump force. These speeds are adjustable in the editor.
- Also another part of this is having a difference between ground friction and air drag 
# Adjustable 
- Check the comments in the script themselves, this is easier to write both for programmers and design . Note, the boosted variables are not described because they are self explanatory given the blood mechanics. 

![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/7d89582a-983c-49b3-81ff-5ca216ba7b2e)

- All that you need to adjust are in the top parent object in the player prefab
![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/6eeaf99a-adaf-47ef-b1a0-4571f549c8b0)

- The dash collider is adjustable, for StabDashAction and SlashDashAction
![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/0227674f-83ae-4cd2-909c-3f2dba87f6e0)

- Sword collider is also adjustable, although this is still temporary for testing but also can be changed so the collider is disconnected from the sword object
![image](https://github.com/StudioAspen/AAAGame2023-2024/assets/36254391/89df8525-cfcf-4ed6-bfd2-911b2e361aeb)