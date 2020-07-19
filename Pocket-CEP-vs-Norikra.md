Pocket-CEP and Norikra are similar tools that present many differences, as well as some similarities. We will expose these differences below.

## Similarities

Pocket-CEP shares some similarities with Norikra. A few of these similarities are:

### Dynamic queries
Both tools support dynamic queries in the case of Norikra, or patterns in the case of Pocket-CEP. There is no need to restart the system to add a new pattern, which allows the user to quickly add, remove o update any pattern. This helps to test quickly the different patterns that will be used in the main architecture, without having to be deploying the full architecture to do so.

## Differences

### Communication with the system

Norikra requires the use of a client to create the streams that will be used in the system. Pocket-CEP does not need a client because everything is managed by HTTP requests.

### Schema for Events

Norikra allows you to define streams and necessary attributes for those events. However, the stream does not forbid to include more attributes when you are sending the event to the stream. In our opinion, this can be confusing for the user. Pocket-CEP works with JSONSchema to define how the event should be written. When it receives the event, the system checks that the event matches the schema defined for the stream is being sent to.