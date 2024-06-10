(By: Wiktor)

This operates assuming the enemies are in the Enemy layer

There is now an Enemy Gate prefab. In it, there is the EnemyVolumeChecker object. this object has an adjustable box collider, designers can tweak the intended volume by editing the box collider. At a specified interval (to avoid needing to check every frame) it checks if there are enemies in the volume. if this is false, it activate the OpenBarrier() function for the Barrier object

For the barrier object, you can alter it's scale as much as you'd like. In the inspector you can specify what happens to it when all enemies in the volume are defeated, it either gets destroyed, or moves along the X, Y, or Z axis. If using a movement, you can assign the speed and amount it moves in the inspector. there is also an animation curve to make the movement of the barrier feel more natural, this probably shouldnt be touched (unless you really want to). If a script calls the barrier's OpenBarrier() function, it will perform the assigned action. This can not be reverted and will only happen once.