# Health
The health, or HP, of the agents is controlled by two main functions: `updateHP` (in `pkg/infra/baseagent.go`) and `hpDecay` (in `pkg/infra/tower.go`). The former increases the agents HP when they eat food. The latter decreases the agents HP at the end of each day. This last operation corresponds to the so-called "costs of living".

In this chapter, we discuss the health model we implemented, in particular the two functions `updateHP` and `hpDecay`.

## Health Information Struct


## updateHP
This function takes the argument `foodTaken`, in addition to the current agent health state parameters "HP level" and the exact "hp" to compute **the amount of gained HP**. The basic idea of this function is to describe diminishing returns. Its implementation is based on the step answer of a 1st order system:

![1st_order_system](https://github.com/SOMAS2021/SOMAS2021/blob/main/docs/wiki_images/updateHP_base_shape.png)

With equation:

> <img src="https://render.githubusercontent.com/render/math?math=\text{newHP} = \text{currentLevel} %2B\text{levelWidth}\cdot(1-e^{-\text{foodTaken}/ \tau})">

## hpDecay