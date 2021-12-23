# Health
The health, or HP, of the agents is controlled by two main functions: `updateHP` (in `pkg/infra/baseagent.go`) and `hpDecay` (in `pkg/infra/tower.go`). The former increases the agents HP when they eat food. The latter decreases the agents HP at the end of each day. This last operation corresponds to the so-called "costs of living".

In this chapter, we discuss the health model we implemented, in particular the two functions `updateHP` and `hpDecay`.

## General Information
### HealthInfo Struct
The parameters describing our health model are given in a struct called `HealthInfo` (in `pkg/utils/health/health.go`):
```
type HealthInfo struct {
	// Maximum HP
	MaxHP int
	// Border between critical and weak state
	WeakLevel int
	// Parameters of the updateHP function
	Width float64
	Tau   float64
	// HP required to leave the critical level and reach the weak level
	HPReqCToW int
	// HP value attributed in the critical level
	HPCritical int
	// Number of days an agent can stay critical before dying
	MaxDayCritical int
}
```
These parameters are initialized when starting the simulation in `main.go`. Further details on the exact meaning and use of the `HealthInfo` variables are given in the above sections.

### Important Modeling Aspects
Before going in details into the two main functions `updateHP` and `hpDecay`, we give some important information about the basic structure of our model.

At the end of every day, the agents are assigned an HP value based on the food the ate and their cost of living. This final HP value is an integer and can have a maximal value of `MaxHP`, and a minimal value of `HPCritical`. 
As its name suggests `HPCritical`, is critical HP value for the agents: they can only survive a number of `MaxDayCritical` at this level, but could fortunately for them upgrade their condition by going to the so called "weak level". This level is defined as the HP value `WeakLevel`. This upgrade happens if the agents are able to increase their HP of `HPReqCToW` (standing for "_HP Req_uired to go from _C_ritical _To_ `W`eak"). The way agents can increase their HP by eating is expressed by the function `updateHP`


## updateHP

This function takes the argument `foodTaken`, in addition to the current agents HP value, and returns the hp value of the agents after eating. 

 The basic idea of this function is to describe diminishing returns. Its implementation is based on the step answer of a 1st order system:

![1st_order_system](https://github.com/SOMAS2021/SOMAS2021/blob/main/docs/wiki_images/updateHP_base_shape.png)

With equation:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{currentLevel} %2B\text{levelWidth}\cdot(1-e^{-\text{foodTaken}/ \tau})">

## hpDecay