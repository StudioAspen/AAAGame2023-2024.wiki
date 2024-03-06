(Written by Mikyle M.)

Moving Platform prefab can be found at ‘Assets/Prefabs/Environment/Placeable’ 
Moving Platform Properties 

Gizmos On - Toggles the visibility of the path gizmos Is 
Looping - Changes whether or not the moving platforms move in a looping fashion 
Speed - The speed that the moving paltform beams move at

![Image](https://media.discordapp.net/attachments/1158839749021278258/1214810042835013632/image.png?ex=65fa7704&is=65e80204&hm=7b48a35a6e0532c6d7c2bcb673ad6a4c3b5f25f5888b08005e0c2981160939fd&=&format=webp&quality=lossless&width=515&height=350)

Gizmos mark the path that the moving platforms move. Gizmos can be easily turned off in the moving platforms’s properties in the inspector

![Image](https://media.discordapp.net/attachments/1158839749021278258/1214810173927850074/image.png?ex=65fa7723&is=65e80223&hm=0979877c6d0720f3876754dbe284c4bfee5eecd6a3ce09aa62f444633cb67040&=&format=webp&quality=lossless&width=550&height=244)

How to adjust the Moving Platform Path The moving paltform has PathPoint game objects as children. Make sure to drag the PathPoint objects into the PathPoint’s list in the inspector. Adjust the order according to which point the laser beam should go first. The position of the path points can be easily adjusted by clicking on them in the hierarchy, and then moving them in the scene view. The gizmos will be updated automatically.

![Image](https://media.discordapp.net/attachments/1158839749021278258/1214810724602220605/image.png?ex=65fa77a6&is=65e802a6&hm=f7bf440dc8100ba7ee149bb3d9d812ecaedb707642c4a40b3e3ead51afd8bb9e&=&format=webp&quality=lossless)

![Image](https://media.discordapp.net/attachments/1158839749021278258/1214810724849811476/image.png?ex=65fa77a6&is=65e802a6&hm=2686caae67044317e0c91dd40ba8b6d64b9ee86fdb40a30c8279a9a18861b590&=&format=webp&quality=lossless)

![Image](https://media.discordapp.net/attachments/1158839749021278258/1214810725097279508/image.png?ex=65fa77a6&is=65e802a6&hm=de91afbf7cd362621ae74c935455d01d3b53c0d5519bdd4cf6ceeee25c041f1c&=&format=webp&quality=lossless)