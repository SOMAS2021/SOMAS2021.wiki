Below is the documentation for how you can use the API to communicate and operate as an agent in the tower.

## Running the simulation

In the command line to run the simulation either enter. `make run` or navigate to cmd/backend/ (`cd cmd/backend/`) and enter go run main.go.

This runs the main.go file. To change parameters in the simulation enter this file and change the following:

* `foodOnPlatform := 100.0` - this sets the total food on the platform. Its exact representation is not yet finalised and at the moment, 1 "food" gives 1 Health Point.
* `numOfAgents := []int{5, 5}` - this is the number of agents to be instantiated in the simulation. Currently the index corresponds to the agent type (as determined by the list in simulation.go in the `createNewAgent(a *abm.ABM, tower *infra.Tower, i, floor int)` function in the `abs := []AgentNewFunc{}` list. Please check this for your version.)
* `agentHP := 100` - the starting HP of each agent.
* `days := 1` - number of days to run the simulation for.
* `daysPerReshuffle := 3` - period of days between reshuffle of agent's floor.


## 