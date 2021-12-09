*******This was reimplemented and needs new docs************

In order to take food from the platform, the following function must be called in an agents `Run()` function.
```go
func (a *Base) TakeFood(amountOfFood float64) float64 
```
It takes the argument `amt` which represents the percentage of the total original food that the agent wants to take. ----need to clarify this (WIP)

If the platform is on the same floor as the agent calling `TakeFood()` then `amt` food is removed from the platform the agent's hp is increased by the amount of food taken. If some food was taken from the platform the function returns `true`. If no food was taken `false` is returned.

If an agent tries to take more food than is on the platform then they take all the food on the platform and that is added to their hp. 

An agent can take as much food as they want.