# Agent Parameters

|Name|Type|Description|
|------|------|------|
|`foodToEat`| `map[string][]int`| The amount of food to eat for various health levels  |
|`waitProbability`| `map[string][]int`| Probability the agent will wait to eat on any given day |  
|`ageLastEaten` | `int` | The age at which the agent last ate  
|`craving` | `int` | The amount of craving the agent has for food which effects the amount of food it is likely to eat | 
|`previousFloor`| `int` | The previous floor the agent was on |
|`intendedFoodToTake`| `food.FoodType` | Amount of food the agent intends to take  |
|`agentResponseMemory`| `map[uuid.UUID][]int` | Maps agentID to hp and their intended food to take  |
|`globalTrust` | `float64` | The overall trust the agent has in other agents in the tower  |
|`trustCoefficients`| `[]float64` | The amount trust score changes by for certain actions  |
|`lastFoodTaken`| `food.FoodType` | Food taken on the previous day  |
|`msgToSendBuffer`| `[]messages.Message` | Buffer of messages the agent wants to send  |
|`sentMessages`| `[]messages.Message` | List of all sent messages  |
|`responseMessages`| `[]messages.Message`| Buffer of all response messages recieved  |
|`requestLeaveFoodMessages`| `[]messages.Message` | Buffer of requests to leave food recieved  |
|`otherMessageBuffer`| `[]messages.Message`  | Buffer of all other messages recieved  |
|`lastPlatFood`| `food.FoodType` |Last seen amount of food on the platform  |
|`lastTimeFoodSeen`|`int`  |Number of days passed since seeing the desired amount of food on the platform  |
|`receivedMessagesCount`| `int`  |Count of the total messages recieved  |
|`messageCounter`| `int`  |Total number of messages we send in a day  |
|`globalTrustLimits`| `[]int`  |Limit to check what personality to choose  |
|`lastAge`| `int` |Age of the agent on the previous day | 
|`healthStatus` |`int`|Current health status of the agent  |
|`currentPersonality`| `string` |Current personality of the agent (selfless, neutral, selfish)  |

# Agent Personalities
Using the trust score parameter, we can decide on how the agent should be acting in it's current environment. This influences how much the agent should eat and at what probability it should eat on a given day.

We defined the separation into three parts (excluding critical): `healthLevelSeparation := int(0.33 * float64(a.HealthInfo().MaxHP-a.HealthInfo().WeakLevel))`

The three personalities are:
* Selfish - the agent will eat, keeping only itself in mind
* Neutral  - the agent will eat, keeping both itself and others in the tower in mind
* Selfless - the agent will eat, with only the other agents in the tower in mind 

From our evolutionary algorithm, the 'genes' of the agent that was fittest were:
```go
	foodToEat := map[string][]int{
		"selfish":  {baseAgent.HealthInfo().HPReqCToW, 34, 52, 22},
		"neutral":  {baseAgent.HealthInfo().HPReqCToW, 10, 46, 10},
		"selfless": {baseAgent.HealthInfo().HPReqCToW, 3, 14, 0},
	}

	waitProbability := map[string][]int{
		"selfish":  {0, 60, 60, 25},
		"neutral":  {0, 21, 16, 64},
		"selfless": {0, 11, 35, 75},
	}
```

n.b when in the critical region (index 0 of the foodToEat and waitProbability), we did not include this as a training value as we believed our agents 'survival instinct' should kick in and hence eat what it needs to leave critical health.


# Agent Strategy

## messages.go
Handles all agent message parsing.
### `getMessage()`
Configures the message type and stores it into the relevant memory buffer.

Buffer options:
* `requestLeaveFoodMessages`
* `otherMessageBuffer`

### `callHandleMessage()`
Calls the correct message handler according to message type. Once parsed the message is removed from the relevant memory buffer.

### `generateMessagesToSend`
Handles messages the user generates and sends independantly. There are two main messages we send:


## Run Function

The agent works via first having predetermined values instantiated through the evolutionary algorithm. The agent is instantiated in the neutral state and first defines a health separation so it can correspond a health level to the amount of matching food required. At each health level, the agent has a predefined `waitProbability` and `foodToEat`. The agent then makes a prerquisite check to see if it has reshuffled in addition to checking whether a day has passed. This is to generate messages for a new day and also to remove old messages that may not have been sent yet. The agent also checks the at amount of food observed on the platform. The agent always check to see the last amount of food that the platform has left with. 

After this, the agent checks whether it has received any messages, in addition to setting its own current health status. It then calls the `callHandleMessage()` function such to hande the messages that it has received. After calling the handle, the agent sends messages corresponding to the function within `a.postDayPassed()`.
```go
func (a *CustomAgentEvo) Run() {

	// agent health band threshold
	healthLevelSeparation := int(0.33 * float64(a.HealthInfo().MaxHP-a.HealthInfo().WeakLevel))

	if a.hasReshuffled() {
		a.postReshuffled()
	}

	if a.hasDayPassed() {
		a.postDayPassed()
	}

	//update last food amount seen on the platform
	if food.FoodType(a.CurrPlatFood()) != a.params.lastPlatFood && a.PlatformOnFloor() {
		a.params.lastPlatFood = a.CurrPlatFood()
	}

	// receive message
	a.getMessage()

	a.params.healthStatus = getHealthStatus(a.HealthInfo(), healthLevelSeparation, a.HP())

	//call the relevant message handler
	a.callHandleMessage()

	a.sendingMessage()

	a.checkAgentResponseMemory() // check if we received the Hp message and intended food message and update trust score

	a.setPersonality()

	// if platform is on floor or floor below match agent response to sent message
	if a.PlatformOnFloor() || (!a.PlatformOnFloor() && a.CurrPlatFood() != -1) {
		a.verifyResponses()
	}

	//----------------------EATING FOOD -------------------------//

	var foodEaten food.FoodType
	var err error
	wait := a.params.waitProbability[a.params.currentPersonality][a.params.healthStatus]

	if rand.Intn(100) >= (wait-a.params.craving) && !a.HasEaten() && a.PlatformOnFloor() {
		a.params.intendedFoodToTake = food.FoodType(a.params.foodToEat[a.params.currentPersonality][a.params.healthStatus])

		// prioritises treaties over our current food behaviour
		a.handleActiveTreatyConditions()

		// eat and update last food
		foodEaten, err = a.TakeFood(a.params.intendedFoodToTake)
		a.params.lastFoodTaken = foodEaten
		// records whether there was food taken
		if foodEaten > 0 {
			a.params.ageLastEaten = a.Age()
		}

		// setting craving to 0 if we are fulfilled otherwise reduce the craving proportional to foodEaten
		if a.params.foodToEat[a.params.currentPersonality][a.params.healthStatus] != 0 {
			a.params.craving -= a.params.craving * (int(foodEaten) / a.params.foodToEat[a.params.currentPersonality][a.params.healthStatus])
		} else {
			a.params.craving = 0
		}

		// error handling
		if err != nil {
			switch err.(type) {
			case *infra.FloorError:
				log.Error("Simulation - team4/agentTraining.go: \t FloorError: is the platform on your floor?")
			case *infra.NegFoodError:
				log.Error("Simulation - team4/agentTraining.go: \t NegFoodError: is calculatedAmountToEat negative?")
			case *infra.AlreadyEatenError:
				log.Error("Simulation - team4/agentTraining.go: \t AlreadyEatenError: Have you already eaten?")
			default:
			}
		}
	}

	//log agent state
	a.Log("team4EvoAgent reporting status:", infra.Fields{"floor": a.Floor(), "hp": a.HP(), "FoodToEat": a.params.intendedFoodToTake, "WaitProbability": a.params.waitProbability, "foodEaten": foodEaten})
}
```


