### **Overview**
This should resolve _most of_ [Issue 40](https://github.com/SOMAS2021/SOMAS2021/issues/40). The proposed message types can be divided into 4 categories
- **`AskMessage`**
Messages that inquires the state of neighboring agents
e.g. `askIdentity` (the "Who are you?" message) or `askIntendedFoodIntake` ("How much food are you going to take?")
- **`StateMessage`**
Messages that announce something about the state of an agent
e.g. `stateIdentity` (the "I am..." message) or `stateIntendedFoodIntake` ("This is how much food I'm intending to take...")
- **`RequestMessage`**
Messages that request something from neighboring agents
e.g. `requestLeaveFood` ("please leave x amount of food on the platform")
- **`ResponseMessage`**
A message indicating either agreement or disagreement.

Notes:
- `StateMessage` is the valid response to an `AskMessage` 
- `StateMessage` is also a valid message on its own
- `ResponseMessage` is the valid response to an `RequestMessage` 
- `ResponseMessage` is _not_ valid messages on its own
- Agents should be allowed to customize their handling of every one of these messages, including ignoring entirely (not processing the received message at all) or extracting the information from a message (or note that the message has been sent) and not react/reply. 

### Architectural Changes
The `Agent` interface has been moved from `globalTypes` package to `infra`, this was to avoid circular dependencies between the messages and agents.
`BaseMessage` on its own is no longer a valid message type to transmit across agents (it does not have a defined `MessageType`, for teams that implemented `BaseMessage` transmissions I edited them to defined message types. Team 3 and Team 6 were affected)
`Agent` interface now implements `Handle` functions for each of the message types. 

**All future message types will need their own handler in the Agent interface and all custom agents will need to implement something (even an empty handler) for the new message type.**

Visitor-pattern was used as opposed to a master switch-case statement for readability, scalability, and safety (this ensures that no agent would ever receive a message they can not parse).

### API
For a custom agent to react to a received message it must call `message.Visit(agent)` like below (snippet from `team1/agent1.go`'s `Run()`:
```go
receivedMsg := a.Base.ReceiveMessage()
if receivedMsg != nil {
	receivedMsg.Visit(a)
} else {
	a.Log("I got no thing")
}
```
The `Visit` function will trigger the correct handler on the agent depending on the message type.
`AskMessage` and `RequestMessage` implement `Reply(...)` which given some parameters will construct and return the matching reply message (e.g. `AskFoodTaken`'s reply will be `StateFoodTaken`).
`StateMessage` `RequestMessage` and `ResponseMessage` implement `Statement()`, `Request()` and `Response()` respectively which returns the numeric values under the messages (e.g. `Statement()` on a `StateFoodTakenMessage(..., 20)` struct will return 20), or the `Response()` of a disagreeing `ResponseMessage` will return false) (these will probably be useful in the custom agent's handling functions)

### Simulation
The current simulation on this PR simulates `team1/agent1` and `team1/agent2` on floors 1 and 2 respectively. `agent1` sends a randomly chosen message to `agent2` and may also receive replies. 
For examples of basic handler functions, please read the implementations under `team1` and try running/tracing the simulation output with this config.

### Conclusion
 This is not a complete implementation, this is a framework on how the common language should function and how we can enforce safe communication with the existing message proposals. Some of the message types have not been written and unique message IDs have not been implemented yet. However, I wanted to PR this semi-WIP so more people could pitch in on message implementation and for agent teams to begin writing their handlers.