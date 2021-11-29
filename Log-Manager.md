# Summary

The log manager encapsulates a map of loggers that can be distributed to agents or structures of the simulation. All loggers can then independently write to a shared logging output (e.g a file or stdout). Loggers are unique using `type`, `subtype`, and `reporter`. A log example:

```
INFO[0000] An agent log                                  reporter="TEAM 6" subtype=SELFISH type=AGENT
INFO[0000] Another agent log                             reporter="TEAM 5" subtype=DELTA   type=AGENT
```

Another example:

```
time="2021-11-29T00:44:53Z" level=info msg="An agent log"      reporter="TEAM 6" subtype=SELFISH type=AGENT
time="2021-11-29T00:44:53Z" level=info msg="Another agent log" reporter="TEAM 5" subtype=DELTA   type=AGENT
```

# Example usage

First, create an instance on the main simulation level. Optionally add an output file (otherwise the default is to log to stdout)

```go
const filepath = "log.txt"
var myLogger LogManager = NewLogger()
myLogger.SetOutputFile(filepath)
```

Now let's create a few loggers. Let's say Team 1 has two different agents that we are testing in the tower. Let's also assume we have an instance `sim` to which we can add agent instances with the constructors `SelfishAgent` or `SmartAgent and one parameter which is a logger pointer

```go
_, agentLoggerSelfish := myLogger.AddLogger("AGENT", "SELFISH", "TEAM 1")
_, agentLoggerSmart := myLogger.AddLogger("AGENT", "SMART", "TEAM 1")
agent1 := SelfishAgent(agentLoggerSelfish)
agent2 := SmartAgent(agentLoggerSmart)
agent3 := SmartAgent(agentLoggerSmart)
agent4 := SelfishAgent(agentLoggerSelfish)
sim.AddAgent(agent1)
sim.AddAgent(agent2)
sim.AddAgent(agent3)
sim.AddAgent(agent4)
```

# Future work

- If requested, JSON support will be added to the log manager (with an output format flag)