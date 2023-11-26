# Requirements
- This audio manager should be accessible by any class / component at anytime (see the singleton design pattern https://gamedevbeginner.com/singletons-in-unity-the-right-way/) 
- The manager should allow the control of volume across different types of sounds music, sfx, and master audio all of them
- Allow other classes / components to have access to `PlaySound(string key)`  function that plays a sound given a key


# Functionality
- Playing a sound
- Setting the sound
	- is looping
	- is following an object
	- volume
	- range of the sound (measured in unity units)