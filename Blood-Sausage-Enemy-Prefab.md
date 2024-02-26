(Written By: Kyle Y. Edited By: Nelson L.)
Ranged/Sausage Demon Enemy

The image below is everything that be be edited, aka the Enemy State Manager and the Sausage Slashable scripts. The only things that needs to be changed is the Spawnpoint variable, which is there is also a prefab of where you can drag onto the scene and the demon will walk to that position and idle there until there is a player in range. If it is left with no reference the default spawnpoint will be the position of the enemy at the start of the scene. All number variables can be changed as you see fit.

![Image](https://media.discordapp.net/attachments/1028103006585114624/1211483043639074857/image.png?ex=65ee5c81&is=65dbe781&hm=0e7624736e2ffd831122ef223bd0a6b4b07fe3dcd2498c270b214a5cdb1c849b&=&format=webp&quality=lossless&width=313&height=350)


Some things to note, bullets will despawn after 100 units of distance or when it collides with a gameobject with a "Player" tag. The enemy also currently does not roam the player's last position, it will automatically deaggro and move back towards the Spawnpoint position in the Enemy State Manager.

To explain how the enemy demon works, there are 5 states that the enemy can be in. These are Idle, Aggro, Attack, Stun, and Death. The diagram below shows how each state can go from one state to another, think of these arrows as actions like player getting into attack range, enemy dying, enemy no longer seeing the player, etc. 
And in the actual scene, we see the enemy demon prefab with it's gizmos, each of the colors represent the ranges of the enemy. 

![Image](https://media.discordapp.net/attachments/1028103006585114624/1211483205836865536/IMG_0126.png?ex=65ee5ca8&is=65dbe7a8&hm=b4800aee58e1b12eb81fe7a5803c792e9b6617da0b660b78d4144429c47f9ce1&=&format=webp&quality=lossless&width=550&height=344)

Blue is the Deaggro Distance, Red is the Aggro Distance, and Black is the Attack Distance. Colors may be different on the scene the three lines on the prefab mean those three things. 
![Image](https://media.discordapp.net/attachments/1028103006585114624/1211483842167447562/image.png?ex=65ee5d40&is=65dbe840&hm=86fb47f496febb398e344e48196b53bce3a5521eb247a14db1db1b384fddb728&=&format=webp&quality=lossless&width=444&height=350)
