# Existing Core Functions

## Health Points:
The custom agent, can call `.HP()` to find its current health. This function returns an `int` type.

Example Usage -
```go
func (a *CustomAgent1) Run() {
	hp := a.HP()
}
```
## Current Floor:
The custom agent, can call `.Floor()` to find its current floor. This function returns an `int` type.

Example Usage -
```go
func (a *CustomAgent1) Run() {
	floor := a.Floor()
}
```
## Universally Unique Identifiers:
The custom agent, can call `.ID()` to find its UUID. This function returns an `string` type.

Example Usage -
```go
func (a *CustomAgent1) Run() {
	uuidCustAgent := a.ID()
}
```
## Checking Available Food on Platform:
The custom agent, can call `.CurrPlatFood()` to check the available food on the platform. This will either return:
1. A `float64` value (!= -1.0) of how much food is on the platform.
2. `-1.0` to indicate that agent does not have 'visibility' of the platform. Currently, a custom agent has 'visibility' of the platform if it is on the agent's floor, or 1 level below the agent's current floor.

Example Usage -
```go
func (a *CustomAgent1) Run() {
	float64Value := a.CurrPlatFood()
}
```
Function Definition - 
```go
func (a *Base) CurrPlatFood() float64 {
	foodOnPlatform := a.tower.currPlatFood
	platformFloor := a.tower.currPlatFloor
	if platformFloor == a.floor || platformFloor == a.floor+1 {
		return foodOnPlatform
	}
	return -1.0
}
```
## Taking Food:
The custom agent, can call `.TakeFood(amountOfFood float64)` to request food. The input type must be of type `float64`, and the function will return the amount of food taken. This could be 0.0 if there is no food left, or the platform is not on the agent floor. The returned number could also be less than the amount requested if there is not that amount of food available on the platform. This function returns an `float64` type.

Example Usage -
```go
func (a *CustomAgent1) Run() {
	foodTaken := a.TakeFood()
}
```
Function Definition - 
```go
func (a *Base) TakeFood(amountOfFood float64) float64 {
	if a.floor == a.tower.currPlatFloor && !a.hasEaten {
		foodTaken := math.Min(a.tower.currPlatFood, amountOfFood)
		a.updateHP(foodTaken)
		a.tower.currPlatFood -= foodTaken
		a.setHasEaten(true)
		a.Log("An agent has taken food", Fields{"floor": a.floor, "amount": foodTaken})
		return foodTaken
	}
	return 0.0
}
```
## Messages:
See the [Communication](https://github.com/SOMAS2021/SOMAS2021/wiki/Communication) page.
