(Written by Yorgelis C.)

Public Variables(Changeable):
- aggroRange: Area within which bomb demon detects and starts chasing player 
- AttackRange: Area in which the bomb demon does jump-attack 
- zigzagSpeed: The speed at which completes the zigzag movement 
- zigzagMagnitude: The lenght of the zigzag(0 turns off the zigzag) 
- ExplosionRadius: Radius of the explosion caused by the landing of the bomb demon, or by being hit by the energy blast 
- explosionBloodLoss: The Amount of blood loss caused by the explosion 
- bloodDropAmount: The blood drop caused by a slash 
- deadTime: Time before the bomb demon is destroyed after entering the dead state 

General Behavior: 
- Attacking State: will chase the player in a zigzag, if the player is within attack range, it will transition into an exploding state, and jump toward the player. 
- Exploding State: instantiates an explosion effect on contact with the player or environment, causing the player to lose blood if in the radius. 
- Dead State: destroys the bomb demon game object after deadTime reaches 0. 

Gizmos:
- Blue Wire Sphere: The aggro area
- Black Wire Sphere: The Attack Area