## **Overview**


There are a variety of parameters that can be changed for the simulation, all of which are listed below

If the program has been started with the `--mode=sim` or no mode flag, then it will run in a single simulation mode and it will use the parameters in file specified by `--configpath` flag, or if there wasn't one specified, then it will use config.json which is already provided. 

If the program has been started with the `--mode=serve` flag, then it will run a simulation endpoint and will be listening for HTTP requests on port 9000. The port can be changed using the `--port` flag. It will read the configuration parameters from the HTTP request body. This mode is used for communicating with the front end.

## **Parameter List**
### Food
* `UseFoodPerAgentRatio` - If true, then it will automatically calculate the total food by multiplying the `FoodPerAgentRatio` by the total number of agents. If false, then the total food will be the amount set by the `FoodOnPlatform` parameter, and the total amount of agents would not affect it
* `FoodPerAgentRatio` - Amount of food per agent. Only used when `UseFoodPerAgentRatio` is true
* `FoodOnPlatform` - Total amount of food on the platform. Only used when `UseFoodPerAgentRatio` is false

### Agents 
The following parameters set the amounts of each agent in the tower: `Team1AgtOne`, `Team1AgtTwo`, `Team2Agents`, `Team3Agents`, `Team4Agents`, `Team5Agents`, `Team6Agents`, `Team7Agent1`, `RandomAgents`

### Health
The available parameters that relate to the health model are: `AgentHP`, `maxHP`, `weakLevel`, `width`, `tau`, `hpReqCToW`, `hpCritical`, `maxDayCritical`, `HPLossBase`, `HPLossSlope`. Full details about what they do and how they work can be found in the [Health](https://github.com/SOMAS2021/SOMAS2021/wiki/Health) wiki page.


### Simulation parameters

* `AgentsPerFloor` - The number of agents initialised per floor
* `TicksPerFloor` - The number of time ticks required for the platform to travel one floor
* `SimDays` - The number of days required to simulate
* `ReshuffleDays` - The interval in days between each reshuffle
* `SimTimeoutSeconds` - Timeout time in seconds

### Logging
* `LogFileName` - Name of the log file. If empty or not initialised, then it will automatically generate the file name using current time
* `LogMain` - If true, it will generate a main log file that includes all the details. If false, it will not, but it will still generate the separate loggers introduced by #179 that are used for the front end. 


