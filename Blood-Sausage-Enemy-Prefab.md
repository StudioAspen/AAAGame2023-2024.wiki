Ranged/Sausage Demon Enemy

The image below is everything that be be edited, aka the Enemy State Manager and the Sausage Slashable scripts. The only things that needs to be changed is the Spawnpoint variable, which is there is also a prefab of where you can drag onto the scene and the demon will walk to that position and idle there until there is a player in range. All number variables can be changed as you see fit.

Some things to note, bullets will despawn after 100 units of distance or when it collides with a gameobject with a "Player" tag. The enemy also currently does not roam the player's last position, it will automatically deaggro and move back towards the Spawnpoint position in the Enemy State Manager.

To explain how the enemy demon works, there are 5 states that the enemy can be in. These are Idle, Aggro, Attack, Stun, and Death. The diagram below shows how each state can go from one state to another, think of these arrows as actions like player getting into attack range, enemy dying, enemy no longer seeing the player, etc. 
And in the actual scene, we see the enemy demon prefab with it's gizmos, each of the colors represent the ranges of the enemy. Blue is the Deaggro Distance, Red is the Aggro Distance, and Black is the Attack Distance. Colors may be different on the scene the three lines on the prefab mean those three things. 