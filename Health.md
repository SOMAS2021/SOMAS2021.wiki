# Health
The health, or HP, of the agents is controlled by two main functions: `updateHP` (in `pkg/infra/baseagent.go`) and `hpDecay` (in `pkg/infra/tower.go`). The former increases the agents HP when they eat food. The latter decreases the agents HP at the end of each day. This last operation corresponds to the so-called "costs of living".

In this chapter, we discuss the health model we implemented, in particular the two functions `updateHP` and `hpDecay`.

## Health Model
### HP Levels
There exist two scales to measure the health of the agents: a HP integer value between 0 and 100, and 4 discrete HP levels. These HP levels are called critical, weak, healthy and strong: 

![HPlevels](https://github.com/SOMAS2021/SOMAS2021/blob/main/Docs/wiki_images/health_categories.jpg)

These 4 levels describe a range of HP values. The parameters that describe the HP levels are listed in a struct called `healthInfo` (in `pkg/utils/globalTypes/health/health.go`). The exact positions of the four HP levels in the HP spectrum are chosen at the beginning of the simulation (in `cmd\backend/main.go`). These positions are described by:
```
StrongLevel    int 
HealthyLevel   int
WeakLevel      int
```
The values given to these levels correspond to the lower HP limit, and the critical level is therefore defined by the number 0. For now, these parameters are chosen to be 

```
strongLevel := 55
healthyLevel := 25
weakLevel := 5
```

Once the HP levels are defined, the "width" of each level can be directly computed inside the struct as:
```
WidthStrong:    float64(100 - StrongLevel),
WidthHealthy:   float64(StrongLevel - HealthyLevel),
WidthWeak:      float64(HealthyLevel - WeakLevel),
WidthCritical:  float64(WeakLevel),
```
These parameters will be useful for computation later on, and are therefore defined as `float64`. 

### Food Requirements
In addition to the HP levels, additional parameters are needed to start the simulation. These additional parameters are, among others, values describing the "food requirements" for each HP levels. When starting at the lower border of a given level, a minimal amount of food is required for the agents to wake up in that same HP level the following day. These food requirements variables are defined as:
```
FoodReqStrong  float64 
FoodReqHealthy float64
FoodReqWeak    float64
FoodReqCToW    float64
```
and are given the following values for now:
```
foodReqStrong := 20.0
foodReqHealthy := 15.0
foodReqWeak := 10.0
```

### Critical Level Case
The critical level is a special case. In this level, the agents stays constantly at HP=1 if they don't eat, but can only stay a maximum number of days at this level:
```
MaxDayCritical int
```
This number of days is set to `maxDayCritical := 3`for now.

However, it is possible to escape the critical level by eating a small amount of food:
```
FoodReqCToW    float64
```
set to `foodReqCToW := 2.0` in `main.go`. This amount of food brings the agents directly from the critical state to the lower limit of the weak level.


## updateHP
This function takes the argument `foodTaken`, in addition to the current agent health state parameters "HP level" and the exact "hp" to compute **the amount of gained HP**. The basic idea of this function is to describe diminishing returns. Its implementation is based on the step answer of a 1st order system:

![1st_order_system](https://github.com/SOMAS2021/SOMAS2021/blob/main/Docs/wiki_images/updateHP_base_shape.png)

With equation:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{currentLevel} %2B\text{levelWidth}\cdot(1-e^{-\text{foodTaken}/ \tau})">

The above function goes through the point `currentLevel` (for example `HealthyLevel`) for `foodTaken=0`, and saturates towards `newHP`--> `currentLevel+levelWidth`. This would be correct if all days would start exactly at the `currentLevel`. As a day can start within the range `levelWidth` (see `hpDecay`for details), we have to shift the curve to the left so that `currentHP` is now the value of our function for `foodTaken=0`:

![1st_order_system_shifted](https://github.com/SOMAS2021/SOMAS2021/blob/main/Docs/wiki_images/updateHP_multiple_curves.png)

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{currentLevel}%2B \text{levelWidth}\cdot(1-e^{\frac{-(\text{foodTaken}%2B\text{shift})}{\tau}})">

where `shift` is equal to 

> <img src="https://render.githubusercontent.com/render/math?math=\text{shift} = -\tau\ln(1-\frac{\text{currentHP}-\text{currentLevel}}{\text{levelWidth}})">

We can insert this last expression for `shift` in the function above to get our final result:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{currentLevel} %2B \text{levelWidth} - e^{\text{foodTaken} / \tau}\cdot (\text{leveWidth}-\text{currentHP}%2B\text{currentLevel})">

### Detailed Derivation
We give here a detailed derivation of the equations mentioned above.

![derivation_part_1](https://github.com/SOMAS2021/SOMAS2021/blob/main/Docs/wiki_images/updateHP_derivation_part_1.PNG)

![derivation_part_2](https://github.com/SOMAS2021/SOMAS2021/blob/main/Docs/wiki_images/updateHP_derivation_part_2.PNG)

## hpDecay