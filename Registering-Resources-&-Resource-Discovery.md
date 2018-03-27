1. Overview 

- Resource Discovery is a key part of the IoTivity Base Layer. It consists of two main functionalities: Resource Registration and Resource finding 

- Discovery is a client-server operation. A device acting in a server role registers its public resources with the stack, making them discoverable by a device acting in a client role which sends multicast or unicast discovery requests. Note that all IoTivity devices are to some extent able to perform both client-type operations (sending RESTful requests and waiting for replies) and server-type operations (receiving RESTful requests and responding to them), so the “role” terminology is preferred for clarity.

- For application developers, a set of simple and direct C++ APIs have been provided to initiate these operations.

Registering a resource requires two basic items: URI path (how to reach the resource) and Handler ( a routine used to process requests from the stack for that resource). 

* The URI path should be rooted (in other words, starting with a slash). 
* The stack will construct the fully qualified URI by adding the URI authority to the provided URI path.

For example, given a service running on port 5683 on a device at IP address 192.168.1.1, if a resource is registered with a URI path “/light/1”, the resulting fully qualified URI is
  oc://192.168.1.1:5683/light/1
which uniquely identifies the resource's location (IP address, port, and path).

- Sequence Diagram

Sequence Diagram outlines the operations performed in the stack when a resource is registered.

![](https://wiki.iotivity.org/_media/seq_register_resource.png)

2. C SDK ? 

Here are the relevant C API functions:
  From iotivity/resource/csdk/stack/include/ocstack.h:

 - OCCreateResource (server) - creates a resource.
 - OCDoResponse (server) - Sends a response to a request.
 - OCDoResource (client) - Discovers or performs requests on a resource specified by a URI.

