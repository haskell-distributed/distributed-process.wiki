**This page is under construction**

This is a tutorial introduction to `Network.Transport`. Network.Transport is a network abstraction layer which offers the following concepts:

* Network nodes are represented by `EndPoint`s.
* `Connection`s between endpoint are lightweight and unidirectional (`send` but no per-connection receive)
* Endpoints are notified of `Event`s such as incoming messages and new or closed incoming connections.

In this tutorial we will create a simple "echo" server _S_. Whenever a client _C_ opens a new connection _c_ to _S_, _S_ in turns opens a connection _c'_ to _C_. All messages that _C_ sends to _S_ on _c_ will be echoed by _S_ on _c'_ back to _C_.

Here is what it will look like. We can start the server on one host:

    # ./tutorial-server 192.168.1.108 8080
    Echo server started at "192.168.1.108:8080:0"

then start the client on another. The client opens a connection to the server, sends "Hello world", and prints all the `Events` it receives:

    # ./tutorial-client 192.168.1.109 8080 192.168.1.108:8080:0
    ConnectionOpened 1024 ReliableOrdered "192.168.1.108:8080:0"
    Received 1024 ["Hello world"]
    ConnectionClosed 1024

As expected, the client receives three messages: the first event tells the client that the server opened a connection back to the client; the second event tells the client that it received a message on connection 1024 (that is, the connection from the server), and the final event tells the client that the server closed its connection to the client again.

# The client

We will start with the client, because it is simpler. We first need a bunch of imports:

    import Network.Transport
    import Network.Transport.TCP (createTransport)
    import System.Environment
    import Data.String
    import Control.Monad

The client will consist of a single main function.

    main :: IO ()
    main = do

When we start the client we expect three command line arguments. Since the client will itself be a network endpoint, we need to know the IP address and port number to use for the client. Moreover, we need to know the address of the server. 

      [host, port, serverAddr] <- getArgs

Next we need to initialize the Network.Transport layer using `createTransport` from `Network.Transport.TCP` (in this tutorial we will use the TCP instance of Network.Transport). The type of `createTransport` is:

    createTransport :: N.HostName -> N.ServiceName -> IO (Either IOException Transport)
