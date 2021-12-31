## **Overview**


There are a variety of parameters that can be changed for the simulation, all of which are listed below

If the program has been started with the `--mode=sim` or no mode flag, then it will run in a single simulation mode and it will use the parameters in file specified by `--configpath` flag, or if there wasn't one specified, then it will use config.json which is already provided. 

If the program has been started with the `--mode=serve` flag, then it will run a simulation endpoint and will be listening for HTTP requests on port 9000. The port can be changed using the `--port` flag. It will read the configuration parameters from the HTTP request body. This mode is used for communicating with the front end.

## **Parameter List**
### Food
* `UseFoodPerAgentRatio` - If true, then it will automatically calculate the total food by multiplying the `FoodPerAgentRatio` by the total number of agents. If false, then the total food will be the amount set by the `FoodOnPlatform` parameter, and the total amount of agents would not affect it
* `FoodPerAgentRatio` - Amount of food per agent. Only used when `UseFoodPerAgentRatio` is true
* `FoodOnPlatform` - Total amount of food on the platform. Only used when `UseFoodPerAgentRatio` is false



