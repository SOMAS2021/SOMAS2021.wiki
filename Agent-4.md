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
|`currentPersonality`| `string` |Current personality of the agent (selfish, neutral, selfless)  |

# Agent Personalities
Using the trust score parameter, we can decide on how the agent should be acting in it's current environment. This influences how much the agent should eat and at what probability it should eat on a given day.

We defined the separation into three parts (excluding critical):  
 `healthLevelSeparation := int(0.33 * float64(a.HealthInfo().MaxHP-a.HealthInfo().WeakLevel))`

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

## Message Handling
Handles all agent message parsing in `messages.go`.

### `getMessage()`
Configures the message type and stores it into the relevant memory buffer.

Buffer options:
* `requestLeaveFoodMessages`
* `otherMessageBuffer`

### `callHandleMessage()`
Calls the correct message handler according to message type. Once parsed the message is removed from the relevant memory buffer.

### `generateMessagesToSend`
Handles messages the user generates and sends independantly. There are two main messages we send:
* Request Agent above us to leave critical food amount when we have critical HP.
* Ask HP and Ask Intended Food Intake to figure out if the person is taking excessive food.

### Handling received messages
We have various handlers when a message received. Most send the truthful response.
State and repsonse handlers also manipulate trust values. For example:
```go
func (a *CustomAgentEvo) HandleResponse(msg messages.BoolResponseMessage) {
	response := msg.Response()
	if !msg.Response() {
		a.addToGlobalTrust(-a.params.trustCoefficients[1])
	} else {
		a.checkForResponse(msg)
	}
	a.Log("Team4 agent received a Response message from ", infra.Fields{"floor": msg.SenderFloor(), "response": response, "global_trust": a.params.globalTrust})
}
```
`HandleResponse()` ->  If no response message is found decrease global trust, else call `checkForResponse()`.

## Treaty Handling
Handles all treaty parsing in `treaty.go`.

### `HandleProposeTreaty()`
This function handles all proposed treaties received from other agents. The switch case automatically rejects poor treaty conditions. If accepted the agent signs the treaty and adds it to agent memory. A message is sent to acknowledge the signing of the treaty and is further propogated using `propogateTreaty()`.

### `propogateTreaty`
Sends an accepted treaty to the floor below.

### `handleActiveTreatyConditions()`
Takes all active treaties from memory and updates particular agent parameters according to treaty request.

## Run Function

The agent works via first having predetermined values instantiated through the evolutionary algorithm. The agent is instantiated in the neutral state and first defines a health separation so it can correspond a health level to the amount of food required. At each health level, the agent has a predefined `waitProbability` and `foodToEat`. The agent then makes a prerquisite check to see if it has reshuffled in addition to checking whether a day has passed. This is to generate messages for a new day and also to remove old messages that may not have been sent yet. The agent also checks the at amount of food observed on the platform and uses this to update the amount of food it saw last.  

After this, the agent checks whether it has received any messages, in addition to setting its own current health status. It then calls the `callHandleMessage()` function to hande the messages that it has received. After calling the handle, the agent sends messages corresponding to the function within `a.postDayPassed()`. The function within `a.postDayPassed()` is `a.generateMessagesToSend()` which pre-generates the messages to send within any given day. The agent then checks whether the agent has received a HP and and IntendedFoodTaken Messages to correlate the HP and the food an agent has taken. If an agent takes too much, the global trust score is reduced whilst an agent intending to take less than or equal to a given amount of food are rewarded through an increase in global trust score. After this, the agent sets its personality, in accordance with the updates trust score and decides whether to take food dependent on its current craving value and `waitProbability`. The agent further verifies any messages to see whether it can correspond a response to a prior message it has sent and to update overall trust score.

If the platform is on the floor of the agent, it calculates its `intendedFoodToEat` and then makes sure that it is abiding by treaties. After all updates, the agent will determine how much food it desires based on its `currentPersonality` and `healthstatus`. The health status determines the `waitProbability` which is a  probability of whether or not to eat. The agent then takes a food according to this amount. The agent then sets its `ageLastEaten` if the agent has eaten. The agent updates its overall cravings dependent on the amount of food it has eaten and whether it has been satisfied by the amount it has eaten. If the food actually eaten is equal to the intended food eaten, the cravings are set to 0, otherwise it is updated to a percentage of the current cravings as the agent is not fully satisfied.


<details>
<summary>Expand for run function</summary>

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

</details>

