# Agent parameters

## Agent knowledge:
Agent 3 will be able to remember facts in order to make decisions. The variables in their memory are:

- `floors []int` -> Stores the floors the agent has been in before. This information is used on reshuffles to set our mood.
- `friends []int` -> Stores the ID of the agents they have met before. 
- `friendships []float` -> Stores our affection for the agents we have met. Affection range is 0-1 (0 = dislike, 1 = like). The position at which an agent's id is stored in our friends[] slice corresponds to the position in which the affection we have for that agent is stored in the friendship[] slice.
- `lastHP int` -> Stores the last recorded HP value. Currently used to check a new day has started.



