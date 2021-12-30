# Custom Parameters

## Data Parameters

These parameters are used to track information:
* `foodEaten food.FoodType` - The amount of food the agent has eaten the last time the platform was on their floor. 
* `daysHungry int` - the number of consecutive days the agent has eaten 0 food. 
* `seenPlatform bool` - set to true the first time the agent is able to see the current plate on a given day. This allows the agent to take food and get ready for the next day.
* `prevHP int` - used to determine how much the agent's HP has changed in order to influence moods.
* `prevFloors []int` -  allows the agent to keep track of what floors they have been on.

## Strategic Parameters
Parameters used to inform the agent's decision making:

### Agent Personality Traits: 
Each agent is initialised with a score between 0 to 100 for the Big 5 Personality traits.

* `openness int` 
  - `High` -> Does not get negatively affected by reshuffles, looks forward to a new day. More likely to read inbox messages and more likely to accept requests/cooperate on new treaties.
  - `Low` -> Less likely to cooperate with other agents. Will approach change with more caution and will become selfish when at a new lowest floor level.

* `conscientiousness int` 
  - `High` -> Plans ahead, attentive and takes into account information from messages.
  - `Low` -> No planning, more likely to break treaties and fail to complete assigned tasks.

* `extraversion int` 
   - `High` -> Very likely to communicate, will like to share a lot of information
   - `Low` -> Does not like to communicate and is likely to decline requests

* `agreeableness int` 
   - `High` -> More likely to be caring so will go hungry for the betterment of others. Higher likelihood to accept or decline a “request” and increased likelihood, to be honest in a dishonesty sim. They are also more likely to promote social good and act towards that.
   - `Low` -> More likely to be greedy and manipulative.

* `neuroticism int` 
   - `High` -> Will undergo mood swings which result in unstable behaviour. Stressed out by decisions so might ignore messages. Struggles to recover after weak state.
   - `Low` -> Stable, relaxed and resilient. 

	
### Agent Moods:
The personality makeup of an agent determines their default behaviour and mood. At the moment we are working with two conflicting moods of greediness and kindness. These are also altered by various environmental factors and determine how much food the agent attempts to take.

* `Greediness int` - An indication of how greedy the agent is feeling. Ranges from 0 to 100 and initialised to 
¬`100 - agreeableness`.
* `Kindness int` -  An indication of how altruistic the agent is feeling. Ranges from 0 to 100 and initialised to `agreeableness`.


# Agent Instantiation
```
func New(baseAgent *infra.Base) (infra.Agent, error) {
	openness := rand.Intn(100)
	conscientiousness := rand.Intn(100)
	extraversion := rand.Intn(100)
	agreeableness := rand.Intn(100)
	neuroticism := rand.Intn(100)
	return &CustomAgent7{
		Base: baseAgent,
		personality: team7Personalities{
			openness:          openness,
			conscientiousness: conscientiousness,
			extraversion:      extraversion,
			agreeableness:     agreeableness,
			neuroticism:       neuroticism,
		},
		greediness:   100 - agreeableness,
		kindness:     agreeableness,
		daysHungry:   0,
		seenPlatform: false,
		foodEaten:    0,
		prevHP:       100,
		prevFloors:   []int{},
	}, nil
}

}
```

# Custom Agent Strategy
* At each tick: ...

