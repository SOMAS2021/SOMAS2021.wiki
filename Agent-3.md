# Agent parameters

## Agent knowledge

Agent 3 will be able to remember facts in order to make decisions. The variables in their memory are:

- `floors []int` -> Stores the floors the agent has been in before. This information is used on reshuffles to set our mood.
- `friends []int` -> Stores the ID of the agents they have met before. 
- `friendships []float` -> Stores our affection for the agents we have met. Affection range is 0-1 (0 = dislike, 1 = like). The position at which an agent's id is stored in `friends` corresponds to the position in which the affection we have for that agent is stored in `friendships`.
- `lastHP int` -> Stores the last recorded HP value. Currently used to check a new day has started.
- `floorBelow string` -> Stores which agent is living on the floor below us until the next reshuffle.
- `floorAbove string` -> Stores which agent is living on the floor above us until the next reshuffle.

## Agents Decisions

Agent 3 will be able to take decisions when receiving messages or after signing treaties and store these until they eat. This information is used to symbolize a predetermined decision has been taken instead of “impulsively” eating food depending solely on our hunger and state of mind.

- `foodToEat int` -> Stores how much food we have decided to eat in the next eating period
- `foodToLeave int` -> Stores how much food we have decided to leave on the platform. It is necessary in case we want to: E.g eat 6 food and leave at least 10 food but when the platform arrives we see that it has 13 food. Both statements cannot be fulfilled and so we must prioritize one (this will happen in our food calculation function. 




