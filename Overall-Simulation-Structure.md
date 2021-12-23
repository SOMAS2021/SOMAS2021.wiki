# Overview

This API Document gives an insight into the structure of this simulation.

Within this simulation, there are three notable components - the simulation, the tower, and the agents (separated into Base Agents and Custom Agents). These are explained in further detail below.

Within the API, these components are structured as follows;

The `simulation` package overarches the other objects, holding the state of the Tower, Base Agents and their corresponding Custom Agents. It is responsible for creating the objects (receiving parameters from the `main.go` file), and calling the run functions of the Tower and Agents.

Both the `tower` and the `baseAgent` structs are collected in a package called `infra`. This holds the core tower functions (including the `Tick()` function) and the base agent functions (including the `Run()` and `IsDead()` functions), that allow the simulation and custom agents to access relevant information. These two structs are within the same package to allow visibility of private variables that are not to be shared with the entire simulation, in particular with custom agents.

The custom agents, implemented by agent teams, are found in `pkg/agents` folder. These are instantiated by simulation (see `simAgent.go`) and are held in a map structure in the `SimEnv` struct.

GlobalTypes is used in order to keep certain variables the same throughout the whole simulation, structures that need this information can hold the relevant structs as pointers which allows for global coherency. 


# Resources (specific examples)

## Simulation 
Below are some notes on each of the files within the Simulation package:

simulation.go: Creates a new simulation environment and initialises the simulation. Calls the simulation loop and counts the number of agents in the simulation. 
simIteration.go: Sets the world and then executes these functions in the following order: 
    `SimulationLoop`: logs, replaces agents, calls the agents run functions simultaneously, calls the Tower tick function and increments the current tick by 1. 

    `towerTick`: calls the Tick function in the World Global type.

    `AgentsRun`: runs each agent run function if the agent is alive, else deletes the agent. 
simAgent.go: Generates the initial number of agents.    
    `CreateNewAgent`: creates a base agent and a custom agent for every team. 

## Towers 
## Agents
To allow for different variations of Agents, an interface is used to define the core functions of an Agent - on top of which unique agents can be implemented. With this definition all custom agents, and base agents can be classified as agents. This can be found in `globalTypes/agent`:
```
type Agent interface {
	Run()
	IsAlive() bool
}
```
### Base Agents
Base Agents exist in the `infra` package (`infra/baseagent.go`) and contain the core information of an agent in the simulation. Examples of this include the `hp`, `id`, its `floor` etc. These are private variables as to restrict direct access by custom agents, preventing manipulation of agent information during the simulation.

```
type Base struct {
	id          string
	hp          int
	floor       int
	agentType   int
	inbox       *list.List
	tower       *Tower
	mx          sync.RWMutex
	logger      log.Entry
	hasEaten    bool
	daysInState int
}
```
Custom agents can access relevant information through 'getter' functions which simply return the variable (preventing manipulation), for example:
```
func (a *Base) HP() int {
	return a.hp
}
```
### Custom Agents
To be classified as an agent type, the custom agents contain two core functions `func (a *CustomAgentRandom) Run()` and the `IsDead()` function (located in its Base Agent). The remainder of the parameters, the struct definition and computation is up to agent teams and will vary on a case to case basis.
## Global Types

`DayInfo`: structure which holds the value of ticks that the platform stays on each floor, number of ticks per day, number of simulation days, days and ticks between agents reshuffling, the total ticks that the simulation is run and the current tick.

```
type DayInfo struct {
	TicksPerFloor     int
	TicksPerDay       int
	SimulationDays    int
	DaysPerReshuffle  int
	TicksPerReshuffle int
	TotalTicks        int
	CurrTick          int
}
```


To set a new object of type DayInfo, one needs to call NewDayInfo with parameters, the ticks the platform stays on each floor, the ticks per day, the simulation days and the days between agents reshuffling.

```
func NewDayInfo(TicksPerFloor, TicksPerDay, SimulationDays, DaysPerReshuffle int) *DayInfo
```

