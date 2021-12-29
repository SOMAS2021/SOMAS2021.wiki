# Custom Parameters
* `selfishness int` - How selfish the agent currently is. Takes values 0 to 3 inclusive, with 3 being the most selfish and 0 the most selfless.
* `lastMeal food.FoodType` - The amount of food that was taken the last time the agent tried to take food. 0 represents no food was taken despite the agent attempting to eat. This is not updated during ticks when `attemptToEat` is `false`.
* `daysSinceLastMeal int` - the number of days since the agent took food. This is set to 0 as soon as the agent successfully takes food and is incremented when the platform passes the agent's floor.
* `currentAim int` - represents what the agent currently wants to do. Takes values 0 to 2:
   * `0` - willing to lose health
   * `1` - aiming to maintain health
   * `2` - aiming to gain health
* `satisfaction int` - represents how content the agent currently is with its situation. Updated when the agent tries to eat and is influenced by low or high health, and failing to take food.
* `daysAlive int` - is incremented whenever the platform passes the agent's floor
* `attemptToEat bool` - used to track the first tick when the platform is at the agent's floor, so the agent only tries to take food once whilst the platform is at its floor.

# Agent Instantiation
```
func New(baseAgent *infra.Base) (infra.Agent, error) {
	return &CustomAgent5{
		Base:              baseAgent,
		selfishness:       3,
		lastMeal:          0,
		daysSinceLastMeal: 0,
		currentAim:        0,
		satisfaction:      0,
		daysAlive:         0,
		attemptToEat:      true,
		// TODO: Requires message passing
		// memory:            map[string]Memory{}, // Memory of other agents, key is agent id
	}, nil
}
```

# Custom Agent Strategy
* Each tick, the value of selfishness is updated
    * If the agent is satisfied, they reduce their selfishness
    * If agent is not satisfied or has not eaten in 2 or more days they increase their selfishness
    * This is a temporary setting, when messages are implemented this value will be set by the social network of the agent
* The current aim of the agent is then updated
    * If fully selfish, aim is to increase hp regardless
    * Multiple threshold values of whether to increase, maintain or lose hp based on current hp and selfishness
    * Minimum aim of maintaining hp at half health
* Make decision on attempted amount of food to take
    * If in critical state, only take 1 food to get out
    * If aim is to maintain hp, calculate the amount of food needed to do so
    * If aim is to increase food take the amount needed to increase hp by 95% of the maximum possible increase
* Check if platform is on your floor and you have not yet attempted to eat in that day
    * Try to take food, store the amount actually taken
    * Update satisfaction based on amount of food taken and current hp
    * Set attempt to eat to false
* Once platform has passed your floor, have this be a day passing
    * Update parameters related to counting days
    * Reset attempt to eat parameter
