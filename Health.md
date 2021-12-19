# Health
The health, or HP, of the agents is controlled by two main functions: `updateHP` (in `pkg/infra/baseagent.go`) and `hpDecay` (in `pkg/infra/tower.go`). The former increases the agents HP when they eat food. The latter decreases the agents HP at the end of each day. This last operation corresponds to the so-called "costs of living".

In this chapter, we discuss the health model we implemented, in particular the two functions `updateHP` and `hpDecay`.

## Health Model
There exist two scales to measure the health of the agents: a HP integer value between 0 and 100, and 4 discrete HP levels. These HP levels are called critical, weak, healthy and strong. These 4 levels describe a range of HP values. The parameters that describe the HP levels are listed in a struct called `healthInfo` (in `pkg/utils/globalTypes/health/health.go`). The exact positions of the four HP levels in the HP spectrum are chosen at the beginning of the simulation (in `cmd\backend/main.go`). These positions are described by:
```
	StrongLevel    int 
	HealthyLevel   int
	WeakLevel      int
```
The values given to these levels correspond to the lower HP limit, and the critical level is therefore defined by the number 0.

Once the HP levels are defined, the "width" of each level can be computed. This will be useful for computation later on. The width is automatically computed inside the struct as:
```
	WidthStrong:    float64(100 - StrongLevel),
	WidthHealthy:   float64(StrongLevel - HealthyLevel),
	WidthWeak:      float64(HealthyLevel - WeakLevel),
	WidthCritical:  float64(WeakLevel),
```


Depending of the current HP levels the agents have, the evolution of their HP in relation to food will be different.

## updateHP

## hpDecay