# Requirements
- This audio manager should be accessible by any class / component at anytime (see the singleton design pattern https://gamedevbeginner.com/singletons-in-unity-the-right-way/) 
- The manager should allow the control of volume across different types of sounds music, sfx, and master audio all of them
- Allow other classes / components to have access to `PlaySound(string key)`  function that plays a sound given a key


# Functionality
- Playing a sound
- Setting the sound
	- is looping
	- is following an object 
		- (Note: I would not recommend making an audio source the child of the object since that object may depend on a certain number of children objects. Also the child audio source may inherit the scaling and screw with the range of the sound)
	- volume
	- range of the sound
- Allowing the script calling the `AudioManager` to save a reference to the sounds they play and cancel them early 
	- (Note: for example [[Slash]], when you are sliding up a wall you may play a looping sliding sound until you reach the end of that wall when you want to stop playing that sound)