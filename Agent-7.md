# Custom Parameters

## Data Parameters

These parameters used to track information:
* `foodEaten food.FoodType` - The amount of food the agent has eaten the last time the platform was on their floor. 
* `daysHungry int` - the number of days the agent has eaten 0 food. 
* `seenPlatform bool` - set to true the first time the agent is able to see the current plate on a given day. This allows the agent to take food and get ready for the next day.
* `prevHP int` - used to determine how much the agent's HP has changed in order to influence moods.
* `prevFloors []int` -  allows the agent to keep track of what floors they have been on.

## Strategic Parameters
Parameters used to inform the agent's decision making:

### Agent Personality Traits: 
Each agent is initialised with a score between 0 to 100 for the Big 5 Personality traits.

* `openness int` 
  - `High` -> Does not get negatively affected by reshuffles, looks forward to a new day.
  - `Low` -> Gets negatively affected by reshuffles. 

* `conscientiousness int` 
  - `High` -> plans ahead, attentive and takes into account messages
  - `Low` -> no planning, fails to complete assigned tasks

* `extraversion int` 
   - `High` -> very likely to communicate, will share a lot of information
   - `Low` -> does not like to communicate

* `agreeableness int` 
   - `High` -> caring so more likely to go hungry for the betterment of others, trustworthy
   - `Low` -> greedy, manipulative

* `neuroticism int` 
   - `High` -> dramatic mood swings, struggles to recover after weak state
   - `Low` -> stable, relaxed and resilient 

	

* `selfishness int` - How selfish the agent currently is. Takes values 0 to 3 inclusive, with 3 being the most selfish and 0 the most selfless.
* `currentAim int` - represents what the agent currently wants to do. Takes values 0 to 2:
   * `0` - willing to lose health
   * `1` - aiming to maintain health
   * `2` - aiming to gain health
* `satisfaction int` - represents how content the agent currently is with its situation. Updated when the agent tries to eat and is influenced by low or high health, and failing to take food.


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
* At each tick:
   1. the value of selfishness is updated:
      * if the agent is fully satisfied, it reduces its selfishness
      * if agent is not satisfied or has not eaten in 2 or more days, it increases its selfishness

   2. the current aim of the agent is updated:
      * if the agent is fully selfish, aim to increase health
      * otherwise, the agent uses its current health and selfishness to decide if it wants to increase, maintain or lose health.

   3. a decision is made on how much food to take 
      * if in critical state (`HP < 10`), take 1 food to get out
      * otherwise, if the aim is to maintain health, calculate the amount of food needed to do so
      * otherwise, if the aim is to increase health, take the amount needed to increase health by 95% of the maximum possible increase

  4. if the platform is on the agent's floor and it has not yet attempted to eat in that day:
     * try to take food as calculated above, and store the amount actually taken
     * if some food was taken, reset `daysSinceLastMeal`
     * update satisfaction based on amount of food taken and current health

  5. if the platform has just passed the agent's floor:
     * increment `daysAlive` and `daysSinceLastMeal`
     * reset attempt to eat parameter to `true`
