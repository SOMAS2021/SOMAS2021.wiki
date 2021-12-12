# Existing Core Functions

## Health Points:
The custom agent, can call `.HP()` to find its current health.
Example -
```
func (a *CustomAgent1) Run() {
	a.HP()
}
```
## Current Floor:
The custom agent, can call `.Floor()` to find its current floor.
Example -
```
func (a *CustomAgent1) Run() {
	a.Floor()
}
```
## Universally Unique Identifiers:
The custom agent, can call `.ID()` to find its UUID.
Example -
```
func (a *CustomAgent1) Run() {
	a.ID()
}
```
## Checking Available Food on Platform:
The custom agent, can call `.CurrPlatFood()` to check the available food on the platform. This will either provide:
1. A `float64` value (!= -1.0) of how much food is on the platform.
2. `-1.0` to indicate that agent does not have 'visibility' of the platform. Currently, a custom agent has 'visibility' of the platform if it is on the agent's floor, or 1 level below the agent's current floor.
Example -
```
func (a *CustomAgent1) Run() {
	float64Value = a.CurrPlatFood()
}
```
## Taking Food:
The custom agent, can call `.TakeFood(amountOfFood float64)` to request food. The input type must be of type `float64`, and the function will return the amount of food taken. This could be 0 if there is no food left, or the platform is not on the agent floor. The returned number could also be less than the amount requested if there is not that amount of food available on the platform.
Example -
```
func (a *CustomAgent1) Run() {
	a.TakeFood()
}
```
## Messages:
See the [Communication](https://github.com/SOMAS2021/SOMAS2021/wiki/Communication) page.
