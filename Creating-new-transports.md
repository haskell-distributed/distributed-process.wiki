**This page is under construction**

On this page we describe the TCP Transport as an example for developers who wish to write their own instantiations of the Transport layer. The purpose of any such instantiation is to provide a function

    createTransport :: <transport specific arguments> -> IO (Either <transport specific error> Transport)

For instance, the TCP transport offers

    createTransport :: N.HostName -> N.ServiceName -> IO (Either IOException Transport)

This could be the only function that `Network.Transport.TCP` exports (the only reason it exports more is to provide an API for unit tests for the TCP transport, some of which work at a lower level). Your implementation will now be guided by the `Network.Transport` API. In particular, you will need to implement `newEndPoint`, which in turn will require you to implement `receive`, `connect`, etc. 





***

OLD

***

# Setup

The amount of setup required in `createTransport` will vary from one transport to another. For the case of the TCP transport `createTransport` creates a socket which listens on the specified host/port for incoming connection requests. Addresses of `EndPoint`s in the TCP transport are a triplet `host:port:id`, where the endpoint identifiers are created at every call to `newEndPoint`. Individual endpoints do _not_ set up their own listening sockets; instead, when endpoint A wants to connect to endpoint B at address 198.51.100.1:10080:7 it connects to the socket at 192.51.100.1:10080 and then sends a message that it is interested in endpoint #7.





