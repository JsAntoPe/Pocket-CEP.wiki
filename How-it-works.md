The three main components of our system are:
* Streams
* Patterns
* Subscriptions

## Streams 
A stream is a sequence of timely ordered events. In our systems, the entity has an additional meaning. It serves us as a definition of how the events should be written in a JSON format, so they are validated as they enter the system.


## Patterns
The pattern 

## Subscriptions

A stream has two main attributes:
* id
* jsonSchema

While the id only serves as a unique identifier to identify every stream. The JSON Schema is the one that serves us to define how the stream should be written. We accept any kind of JSON schema since it is treated as a normal JSON object in our system, so it is up to the user's needs to choose the most suitable draft. An example of the definition of a stream would be:


