# Summary

Agents, tower, and simulation all have their own logger object. The logger by default adds the `reporter` field to a log, in addition to the `agent.id` and `agent.type` for agents.

Logging can be done by calling the `Log(message string, fields...Fields)` function, which takes a message input that will be logged, as well as an optional set of fields for data analysis purposes (more details below)

# Example usage

Below are some examples on how to use the logger

## Simple message



