# Messages

Over the course of the project, support for many message types will be added. Each of these message types will implement the `Message` interface contained in the messages package.

The messages package can be imported by:
`import "github.com/SOMAS2021/SOMAS2021/pkg/infra/messages"`

## Basic Definition of a Message

The messages interface is as follows:
```go
//In the github.com/SOMAS2021/SOMAS2021/pkg/infra/messages/message.go file
type Message interface {
	GetMessageType() string 
}
```
Each new message type must implement the above interface by defining the `GetMessageType() string` function. It must also have a pointer to `baseMessage` as one of its attributes. `baseMessage` is shown here:
```go
type baseMessage struct {
	SenderFloor uint64
	ResponseMessageTypeExpected Message
}
```
`baseMessage` has an attribute called `ResponseMessageTypeExpected`. This is used to tell the reciever what type of message the sender is expecting in response. This is useful when ...

## Defining Custom Message Types

This section will describe how to define a new message type. To create a new message type you need to create a new file with the name `<new message type name in camel case>Message.go`. The file need to be included in the messages package by adding the following line to the top of the file.
```go
package messages
```
The new type must include a pointer to `baseMessage` as an attribute
```go
type <new message type name in camel case>Message struct {
	*baseMessage
        //additional attributes
        someInt int
        someString string

}
```
The new type must implement the `Message` interface and so must have the `GetMessageType()` function defined. 
```go
func (msg *<new message type name in camel case>Message) GetMessageType() string{
	return "<new message type name in camel case>Message"
}
```

It should also have a constructor

```go
func New<new message type name in camel case>Message(SenderFloor uint64, someInt int, someString string) *<new message type name in camel case>Message{
	msg := &<new message type name in camel case>Message{
		baseMessage: NewBaseMessage(SenderFloor),
		//additional attributes
                someInt: someInt ,
                someString: someString,
	}
	return msg
}

```
## Currently Defined Message Types
# Sending Messages

To send a message to another agent the `SendMessage` function must be used. It has the following signature.
```go
func (sender *Base) SendMessage(direction int, msg messages.Message)
```
It places a predefined `msg` into the inbox of the agent on the floor indicated by `direction`. `direction` indicates if the message is sent to all agents on the floor above (`direction = 1`) or below (`direction = -1`).
If `direction` is set to a value other than 1 or -1 then the msg is not sent.
**NB: Please only call this function once in an agents Run() function**

## AddToInbox
An unfortunate side effect of the structure of the message passing system is that the following function must be included in every agent package. This is required for each agent to be able to implement the `Agent` interface.
The format of the function must be exactly as below with `<CustomAgent>` being replaces with the type of the agent being defined.
```go
func (a *<CustomAgent>) AddToInbox(msg messages.Message){
	a.Base.AddToInbox(msg)
}
```

# Receiving Messages

Messages can be read from an agents inbox using the `RecieveMessage` function. It has the following signature:
```go
func (a *Base) RecieveMessage() messages.Message
```
The inbox of an agent is a FIFO queue and `RecieveMessage` removes the oldest message from the head of the inbox queue and returns it. 

# Example Useage in Agent Run() Function

```go
func (a *CustomAgent1) Run() {
	
	if a.Base.Exists() {
		log.Printf("Custom agent %s in team 1 has floor: %d", a.ID(), a.Floor())
		msg := *messages.NewAckMessage(uint64(a.Floor()), 3, true)
		log.Printf("Custom agent team 1 has floor: %d", a.Floor())
		if a.Floor() < 9 {a.Base.SendMessage(1, msg)}
		// //make message
		recieved_msg := a.RecieveMessage()
		if recieved_msg != nil {
			log.Printf("Custom agent team 1 has floor: %d, I got a msg from: %d", a.Floor(), recieved_msg.GetMessageType())
		}
		a.TakeFood(1)
		
	} else {
		log.Printf("Agent %s No longer exists", a.ID())
	}
}
```