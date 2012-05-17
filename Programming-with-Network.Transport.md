**This page is under construction**

This is a tutorial introduction to `Network.Transport`. Network.Transport is a network abstraction layer which offers the following concepts:

* Network nodes are represented by `EndPoint`s.
* `Connection`s between endpoint are lightweight and unidirectional (`send` but no per-connection receive)
* Endpoints are notified of `Event`s such as incoming messages and new or closed incoming connections.

In this tutorial we will create a simple "echo" server _S_. Whenever a client _C_ opens a new connection _c_ to _S_, _S_ in turns opens a connection _c'_ to _C_. All messages that _C_ sends to _S_ on _c_ will be echoed by _S_ on _c'_ back to _C_.