On this page we describe the TCP Transport as an example for developers who wish to write their own instantiations of the Transport layer. The sole purpose of any such instantiation is simply to provide a function

    createTransport :: <transport specific arguments> -> IO (Either <transport specific error> Transport)

For instance, the TCP transport offers

    createTransport :: N.HostName -> N.ServiceName -> IO (Either IOException Transport)

This could be the only function that `Network.Transport.TCP` exports (the only reason it exports more is to provide an API for unit tests for the TCP transport, some of which work at a lower level). Your implementation will now be guided by `Network.Transport` API. In particular, you will need to implement `newEndPoint`, which in turn will require you to implement `receive`, `connect`, etc. 




