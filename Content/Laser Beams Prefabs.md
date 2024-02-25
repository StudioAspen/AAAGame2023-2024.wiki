(Written by: Mikyle M.)
They can be found at ‘Assets/Prefabs/Environment/Hazards’
- Horizontal Moving Laser Beam
- Vertical Moving Laser Beam
- Looping Laser Beam

![Image](https://media.discordapp.net/attachments/1158839749021278258/1211106755912667247/image.png?ex=65ecfe0f&is=65da890f&hm=50ce3cd594e653dc0c81a429d2e2f4f71c7b6536f02bb1d3222b7fac528dad47&=&format=webp&quality=lossless&width=550&height=180)


Laser Beam Properties Gizmos On - Toggles the visibility of the path gizmos Is 
Looping - Changes whether or not the laser beams move in a looping fashion 
Damage - How much damage the laser beam does to the player 
Speed - The speed that the laser beams move at

![Image](https://media.discordapp.net/attachments/1158839749021278258/1211106832395935854/image.png?ex=65ecfe22&is=65da8922&hm=b64917d4c0554a6d56d601c5ed5db33791d82ed45c3ee64d6ce6af26d4825213&=&format=webp&quality=lossless&width=550&height=320)

Gizmos mark the path that the laser beams move. Gizmos can be easily turned off in the laser beam’s properties in the inspector


![Image](https://media.discordapp.net/attachments/1158839749021278258/1211106945575030784/image.png?ex=65ecfe3d&is=65da893d&hm=e0e5d8b151441be97db1c4449b11835d3ed47319880eb1cf4d1fa83e425b3f44&=&format=webp&quality=lossless&width=273&height=185)

![Image](https://media.discordapp.net/attachments/1158839749021278258/1211106945801519154/image.png?ex=65ecfe3d&is=65da893d&hm=9e7a6e6b08dc5d53e666fa2e23b9f7af9f51c21743f28280f223f196ab6ab9d6&=&format=webp&quality=lossless&width=273&height=256)

How to adjust the Laser Beam Path The laser beam has PathPoint game objects as children. Make sure to drag the PathPoint objects into the PathPoint’s list in the inspector. Adjust the order according to which point the laser beam should go first. The position of the path points can be easily adjusted by clicking on them in the hierarchy, and then moving them in the scene view. The gizmos will be updated automatically.

![Image](https://media.discordapp.net/attachments/1158839749021278258/1211107123686146079/image.png?ex=65ecfe67&is=65da8967&hm=ca8c842065b0777c0f7a0fe81979d9fec6057c3164f4ee925a9503f5f043b8cc&=&format=webp&quality=lossless&width=364&height=139)

![Image](https://media.discordapp.net/attachments/1158839749021278258/1211107123950395412/image.png?ex=65ecfe67&is=65da8967&hm=f46f824fa06486d6f584c5e527299c36248eaa099716a507fe95cd62efa16749&=&format=webp&quality=lossless&width=182&height=173)

![Image](https://media.discordapp.net/attachments/1158839749021278258/1211107124189335552/image.png?ex=65ecfe67&is=65da8967&hm=9472466e0ee35c4095733ae243a64b12bd0a39faa7e1a3a80b8e2fbe2be49ff5&=&format=webp&quality=lossless&width=182&height=173)