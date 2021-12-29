# Health
The health, or HP, of the agents is controlled by two main functions: `updateHP` (in `pkg/infra/baseagent.go`) and `hpDecay` (in `pkg/infra/baseagent.go`). The former increases the agents HP when they eat food. The latter decreases the agents HP at the end of each day. This last operation corresponds to the so-called "costs of living".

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
        // HP loss when currentHP = weakLevel
	HPLossBase int
	// HP loss slope w.r.t currentHP - weakLevel
	HPLossSlope float64
}
```
These parameters are initialized when starting the simulation in `main.go`. Further details on the exact meaning and use of the `HealthInfo` variables are given in the next sections.

### Important Modeling Aspects
Before giving details into the two main functions `updateHP` and `hpDecay`, we give some important information about the basic structure of our model.

At the end of every day, the agents are assigned an HP value based on the food they ate and their cost of living. This final HP value is an integer and can have a maximal value of `MaxHP`, and a minimal value of `HPCritical`. 
As its name suggests, `HPCritical` is a critical HP value for the agents: they can only survive a number of `MaxDayCritical` at this level, but,fortunately for them, can  upgrade their condition by going to the so called "weak level". This level is defined as the HP value `WeakLevel` and every HP values below are described as "critical state". This upgrade happens if the agents are able to increase their HP of `HPReqCToW` (standing for "HP Required to go from Critical To Weak"). The way agents can increase their HP by eating is expressed by the function `updateHP`.


## updateHP
### General Case

This function takes the argument `foodTaken`, in addition to the current agents HP value, and returns the hp value of the agents after eating. `updateHP` models diminishing returns when eating more and more food. Mathematically, this is expressed by the step response of a 1st order system:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{currentHP} %2B\text{width}\cdot(1-e^{-\text{foodTaken}/ \tau})">

where the two parameters `width` and `tau` are contained in the `HealthInfo` struct, and are initialized with values in `main.go`. The expression

> <img src="https://render.githubusercontent.com/render/math?math=\text{width}\cdot(1-e^{-\text{foodTaken}/ \tau})">

is denoted by `hpChange` in `updateHP`.

![1st_order_system](https://github.com/SOMAS2021/SOMAS2021/blob/main/docs/wiki_images/hpChange.PNG)

Note that it is possible for an agent to get an HP value that is larger than `maxHP` with this function. However, the obtained HP value will be reduced by the cost of living using `hpDecay` (see below). After this operation, the final HP value will be bounded by `maxHP`.

### Special Case: Critical State
In addition to this, the function `updateHP` also gives special treatment to agents in the critical state (`a.hp < a.tower.healthInfo.WeakLevel`). For these agents, the HP update rule is the following:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \min\{\text{HPCritical}%2B\text{HPReqCToW}, \text{currentHP} %2B\text{width}\cdot(1-e^{-\text{foodTaken}/ \tau})\}">

The HP of these agents is therefore in the range

> <img src="https://render.githubusercontent.com/render/math?math=[\text{currentHP},\text{HPCritical}%2B\text{HPReqCToW}]">


## hpDecay
### General Case
At the end of each day, the HP value of the agents will be reduced by the cost of living. This cost of living is larger for an agent with larger HP value than for an agent with lower HP value. The exact relation between HP value, cost of living and HP value at the end of the day is given by the following linear relation:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{currentHP}-\left[\text{HPLossBase} %2B (\text{currentHP-WeakLevel})\cdot \text{HPLossSlope}\right]">

where `HPLossBase` and `HPLossSlope` are initialized at the beginning of the simulation.

To ensure that the HP value at the end of day is bounded by `MaxHP`, we slightly modify the above expression to compute:
> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} =\max\left\{\text{MaxHP}, \text{currentHP}-\left[\text{HPLossBase} %2B (\text{currentHP-WeakLevel})\cdot \text{HPLossSlope}\right]\right\}">

### Special Case: Critical State
Again, the agents in the critical states are treated differently. If, by the end of the day, they achieved to gain `HPReqCToW` HP, meaning if their HP after eating is

> <img src="https://render.githubusercontent.com/render/math?math=\text{currentHP} \geq \text{HPCritical}%2B\text{HPReqCToW}">

they will be upgraded to the `WeakLevel`:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{WeakLevel}">

On the other hand, if they do not fulfill the above condition, They will be kept in the critical state by setting their HP to

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{HPCritical}">

and a counter named `daysAtCritical` will be increased by one. The value of `daysAtCritical` is stored in the `baseagent` structed name `Base`. 

If `daysAtCritical>=MaxDayCritical`, the agents die and are replaced. Note that the counter is reset to 0 if the agent exit the critical state.

