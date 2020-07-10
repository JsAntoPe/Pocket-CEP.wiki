# Welcome to the Pocket-CEP wiki!

Pocket-CEP is a microservice which embeds Siddhi CEP Engine, on a lightweight version, by running on a container. The main differences between Pocket-CEP and Siddhi Docker Version are:
* Pocket-CEP store and work with streams independently of any CEP Engine. These are defined separately, and when a pattern includes them, Pocket-CEP handles the inclusion in the pattern code.
* Pocket-CEP does not need to implement specifically the in-memory operator in case an output complex event in a pattern serves as an input event in another pattern. This is done implicitly by Pocket-CEP.
* Pocket-CEP works only with the Http protocol. Does not implement email or file operations.

In this section, I will start by explaining the key components of the project, as well as giving some examples of how to create and insert these elements in the running container.
* Streams
* Patterns
* Subscriptions