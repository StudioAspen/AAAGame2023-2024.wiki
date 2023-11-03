# Mechanical Requirements
## Requirements
- The sword has a slowly decreasing amount of blood
- when the amount of blood gets low enough the sword will start attacking nearby units
- when the sword is overfed it will give the player increased speed
# Design
- I recommended a state machine because of the relatively simpler behavior of the sword to the enemy AI, since state machines are worst at scaling