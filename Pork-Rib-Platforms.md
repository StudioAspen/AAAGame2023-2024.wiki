(written by: Benicio L. )
# Requirements
- Venus fly trap like platforms
- After standing on the platform for a certain amount of time it will snap shut
- Snapping shut on the player deals damage to the player and knocks them out of the trap
# Notes for Designers~ :3c
the RibPlatform component has notes for what each variable does in the code, but the basics are..
1. this platform waits a certain amount of time (waitTime), before closing.
2. When you land on the platform it starts counting up to waitTime (when WaitingToClose = true), and closes regardless of if the player is still standing on it.
2. When it closes, it creates a hitbox (knockbackTrigger) that knocks the player backwards relative where they're facing  by a set force (launchForce).
3. After knocking the player back the platform is closed, and cannot be stood on by the player (collision shape is swapped to closedCollider), they shouldn't phase through it, ideally the geometry will be made to not allow for the player to get a foothold.
4.Another timer gets started and counts up to timeClosed, upon which it reopens and the player can stand on it again (collision shape is swapped back to openCollider)

have fun yay <3