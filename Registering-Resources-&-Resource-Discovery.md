1. Overview 

- Resource Discovery is a key part of the IoTivity Base Layer. It consists of two main functionalities: Resource Registration and Resource finding 

- Discovery is a client-server operation. A device acting in a server role registers its public resources with the stack, making them discoverable by a device acting in a client role which sends multicast or unicast discovery requests. Note that all IoTivity devices are to some extent able to perform both client-type operations (sending RESTful requests and waiting for replies) and server-type operations (receiving RESTful requests and responding to them), so the “role” terminology is preferred for clarity.

- For application developers, a set of simple and direct C++ APIs have been provided to initiate these operations.

Registering a resource requires two basic items: URI path (how to reach the resource) and Handler ( a routine used to process requests from the stack for that resource). 

* The URI path should be rooted (in other words, starting with a slash). 
* The stack will construct the fully qualified URI by adding the URI authority to the provided URI path.


 