# Mechanical Requirements
## Blood
- The sword has a slowly decreasing amount of blood
- when the amount of blood gets low enough the sword will start attacking nearby units
- when the sword is overfed it will give the player increased speed
## Blood Pools
- when the player character stands here they will gain blood until full, but not overfeed the sword

# Design
- I recommended a state machine because of the relatively simplier behavior of the sword to the enemy AI, since state machines are worst at scaling