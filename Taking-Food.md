In order to take food from the platform, the following function must be called in an agents `Run()` function.
```go
func (a *Base) TakeFood(amt uint64) bool
```
It takes the argument `amt` which represents the amount of food that the agent wants to take. This amount of food is then removed from the platform and the agent's hp is increased by the amount of food taken. If some food was taken from the platform the function returns `true`. If no food was taken `false` is returned.

If an agent tries to take more food than is on the platform then they take all the food on the platform and that is added to their hp. 