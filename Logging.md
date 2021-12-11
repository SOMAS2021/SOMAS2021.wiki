# Summary

Agents, tower, and simulation all have their own logger object. The logger adds some default fields:
- The `reporter` of the log (agent, tower, or simulation)
- The `time` of the log
- The log `level` (will mostly be `info`)

Logging can be done by calling the `Log(message string, fields...Fields)` function, which takes a message input that will be logged, as well as an optional set of fields for data analysis purposes (more details below)

# Example usage

Below are some examples on how to use the logger

## Simple message

In addition to the logging defaults, an agent log will always be printed with:
- The agent type
- The agent ID

```go
func (a *CustomAgent2) Run() {
	a.Log("Custom agent reporting status without using fields")
}
```

Output in log file:

```json
{
  "agent_id":"ddab90ee-7fbf-422d-ae49-0ea25428ddfd",
  "agent_type":1,
  "level":"info",
  "msg":"Custom agent reporting status without using fields",
  "reporter":"agent",
  "time":"2021-12-11T10:17:47Z"
}
```

## Adding fields

If you are doing some machine learning or evolutionary algorithms, you probably need to parse different data points within a log. The logging functionality allows you to separate fields while logging directly, making it effective to use the data.

```golang
func (a *CustomAgent1) Run() {
	a.Log("Reporting agent state", infra.Fields{"health": a.HP(), "floor": a.Floor()})
}
```

Output in log file:

```json
{
  "agent_id":"40804366-51bc-4705-9ecd-21e772174649",
  "agent_type":0,
  "floor":2,
  "health":100,
  "level":"info",
  "msg":"Reporting agent state",
  "reporter":"agent",
  "time":"2021-12-11T10:23:43Z"
}
```

You can then parse the output as a json and then query your data directly using e.g `json_file.health`