# Health
The health, or HP, of the agents is controlled by two main functions: `updateHP` (in `pkg/infra/baseagent.go`) and `hpDecay` (in `pkg/infra/tower.go`). The former increases the agents HP when they eat food. The latter decreases the agents HP at the end of each day. This last operation corresponds to the so-called "costs of living".

In this chapter, we discuss the health model we implemented, in particular the two functions `updateHP` and `hpDecay`.

## Health Model
There exist two scales to measure the health of the agents: a HP integer value between 0 and 100, and 4 discrete HP levels. These HP levels are called critical, weak, healthy and strong. These 4 levels describe a range of HP values, as shown in the following picture:

## updateHP

## hpDecay