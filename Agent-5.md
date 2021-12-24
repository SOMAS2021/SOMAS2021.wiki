# Custom agent Parameters
* lastMeal – float64 – Stores the amount of food taken when last eating
* daysSinceLastMeal – int – Stores a count of how many days since the agent last ate
* Selfishness – float64 – This is a parameter corresponding to how selfish the agent will act at the next TakeFood. How much will it prioritise its own utility over the total to> wer utility. This is varied by the social 
* Memory – map[string]Memory{} – This is maps an agent id of other agents to parameters ‘favour’, ‘trust’ and ‘daysSinceLastSeen’. This is our social network of other agents.
* currentAim – int – Stores a value corresponding to the current aim of the agent
* satisfaction – int – Parameter to determine current satisfaction of our agent
* daysAlive – int – Stores the amount of days that the agent has been alive in the tower
* attemptToEat – bool – Variable that is used to determine whether the agent should attempt to eat when the platform is at their floor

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
