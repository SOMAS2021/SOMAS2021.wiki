# Agent parameters

## Agent knowledge

Agent 3 will be able to remember facts in order to make decisions. The variables in their memory are:

- `floors []int` -> Stores the floors the agent has been in before. This information is used on reshuffles to set our mood.

- `friends []int` -> Stores the ID of the agents they have met before. 

- `friendships []float` -> Stores our affection for the agents we have met. Affection range is 0-1 (0 = dislike, 1 = like). The position at which an agent's id is stored in `friends` corresponds to the position in which the affection we have for that agent is stored in `friendships`.

- `lastHP int` -> Stores the last recorded HP value. Currently used to check a new day has started.

- `floorBelow string` -> Stores which agent is living on the floor below us until the next reshuffle.

- `floorAbove string` -> Stores which agent is living on the floor above us until the next reshuffle.

## Agents decisions

Agent 3 will be able to take decisions when receiving messages or after signing treaties and store these until they eat. This information is used to symbolize a predetermined decision has been taken instead of “impulsively” eating food depending solely on our hunger and state of mind.

- `foodToEat int` -> Stores how much food we have decided to eat in the next eating period

- `foodToLeave int` -> Stores how much food we have decided to leave on the platform. It is necessary in case we want to: E.g eat 6 food and leave at least 10 food but when the platform arrives we see that it has 13 food. Both statements cannot be fulfilled and so we must prioritize one (this will happen in our food calculation function. 

## Agent variables:

Agent 3 will act differently depending on three different variables that define them, which will give the agent different personalities.

- `stubbornness int` -> Defines the likelihood of the agent to read a message. E.g: Stubbornness = 20 means there is a 20% chance that the agent will ignore the message.

- `morality int` -> Defines the willingness of the agent to help others, in other words, how much you care about other agents in the tower.
 
- `mood int` -> Defines how likely the agent is to do things, it will affect its decision-making process.

For the purpose of this agent, we will define personality as the individual differences in characteristic patterns of thinking, feeling, and behaving, as defined by the American Psychology Association. The traits that define an agent's personality are mutable, making our agent adapt its personality depending on the circumstances. 

# Agent generation

```
func New(baseAgent *infra.Base) (agent.Agent, error) {
	return &CustomAgent3{
		Base: baseAgent,
		vars: team3Variables{
			stubbornness: rand.Intn(75), 
			morality:     rand.Intn(100),
			mood:         rand.Intn(100),
		},
		knowledge: team3Knowledge{
			floors:     []int{},
			lastHP:     100,
			friends:    []string{},
			friendship: []float64{},
			floorBelow: "",
			floorAbove: "",
		},
		decisions: team3Decisions{
			foodToEat:   -1,
			foodToLeave: -1,
		},
	}, nil
}
```

# Agent strategy
<p>As far as our agent strategy goes, we have created an agent that adapts to the circumstances. Every day, depending on their hunger (HP), their morality and mood will change in `changeNewDay(agent a)`. If that day there has been a reshuffling, the mood will also change depending on the new floor number we are in as well as restarting some knowledge variables like who their neighbors are. Every tick we try to eat and calculate how much the agent would like to eat with the takeFoodCalculation function. If it manages to eat, decisions are reset. 


```
func (a *CustomAgent3) Run() {
	//Update agent variables at the beginning of day (when HP has been reduced)
	if a.HP() < a.knowledge.lastHP { //will adapt to new HP function soon
		changeNewDay(a)
	}

	//Update agent variables at the beginning of reshuffle (when floor has changed)
	if len(a.knowledge.floors) == 0 || a.knowledge.floors[len(a.knowledge.floors)-1] != a.Floor() {
		changeNewFloor(a)
	}

	//receive and acknowledge Message

	//send a message in response

        //try to eat
	a.TakeFood(float64(takeFoodCalculation(a)))

	//Update variables right after eating
	if a.HP() > a.knowledge.lastHP { //will adapt to new HP function soon
		a.knowledge.lastHP = a.HP()
		a.decisions.foodToEat = -1
		a.decisions.foodToLeave = -1
	}

	//send Message (maybe)

}

```