# Description
- Killing enemies provides a percentage increase in all movement that last 4 days of real world time (permanent)
- This both decreases and increases values, this is determined by the difference between the base value and the boosted value. I am assuming if the boosted value is less than the base value you want that value to be smaller, so the the speed buff continues to decrease it by the percentage. (vise versa for increasing value)
- The percentage is a NON-compounding effect on top of the calculated overfed boosted value, so here is the order of operations
	- Calculate over fed bonus, some value between the `baseValue` and `boostedValue`, lets say this is `calculatedValue`
	- If each enemy gives a `1%` boost then we do `calculatedValue * 0.01 =` `percentBonus`, then we add `percentBonus` to the `calculatedValue` for every enemy
	- Then that final value is check with any limits set depending on the movement

# Extra Notes
- There is added dash duration limit that will override all bonuses to speed (applies to all dashes, regular and dash attacks)
- To adjust movement boosts its called `deathSpeedIncrease`
	- Ranged/Melee, on each respective state managers
	- Flick Enemy, `FlickEnemyStabable`
	- Bomb enemy, `bombDemonBlastedEffect`