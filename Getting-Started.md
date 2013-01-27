You will need a Haskell development environment and we recommend
installing the latest version of the
[Haskell Platform](www.haskell.org/platform/) if you've not done
so already.

Once you're up and running, you'll want to get hold of the distributed-process
library and a choice of network transport backend. This guide will use
the network-transport-tcp backend, but the simplelocalnet or inmemory
backends are also available on github, along with some other experimental
options.

### Creating a node

Cloud Haskell's *lightweight processes* reside on a 'node', which must
be initialised with a network transport implementation and a remote table.
The latter is required so that physically separate nodes can identify known
objects in the system (such as types and functions) when receiving messages
from other nodes. We'll look at inter-node communication later, so for now
it will suffice to pass the default remote table, which defines the built-in
stuff Cloud Haskell needs at a minimum.

Our TCP network transport backend needs an IP address and port to get started
with, and we're good to go...

```haskell
main :: IO ()
main = do
  Right (t, _) <- createTransport "127.0.0.1" "10501" defaultTCPParameters
  node <- newLocalNode t initRemoteTable
  ....
```

And now we have a running node.

### Spawning processes, sending and receiving messages

We can start a new lightweight process with `forkProcess`, which takes a node,
a `Process` action - because our concurrent code will run in the `Process`
monad - and returns an address for the process in the form of a `ProcessId`.
The process id can be used to send messages to the running process - here we
will send one to ourselves!

```
-- in main
  _ <- forkProcess node $ do
      -- get our own process id
      self <- getSelfPid
      send self "hello"
      hello <- expect :: Process String
      liftIO $ putStrLn hello
      return ()
```

Lightweight processes are implemented as `forkIO` threads. In general we will
try to forget about this implementation detail, but for now just note that we
haven't deadlocked ourself by sending to and receiving from our own mailbox
in this fashion. Sending a message is a completely asynchronous operation - even
if the recipient doesn't exist, no error will be raised and evaluating `send`
will not block the caller.

Receiving messages works the other way around, blocking the caller until a message
matching the expected type arrives in the process (conceptual) mailbox.
If multiple messages of that type are in the queue, they will be returned in FIFO
order, otherwise the caller will be blocked until a message arrives that can be
decoded to the correct type.

Let's spawn another process on the same node and make the two talk to each other.

```haskell
main :: IO ()
main = do
  Right (t, _) <- createTransport "127.0.0.1" "10501" defaultTCPParameters
  node <- newLocalNode t initRemoteTable
  _ <- forkProcess node $ do
      echoPid <- spawnLocal $ forever $ do
          r <- receiveWait [
              match (\((sender :: ProcessId), (msg :: String)) -> send sender msg >> return ())
            , match (\(m :: String) -> say $ "printing " ++ m)
            ]
      -- send some messages!
      self <- getSelfPid
      send (self, "hello")
      m <- expectTimeout 1000000
      case m of
        Nothing  -> die "nothing came back!"
        (Just s) -> say $ "got back " ++ s
```

Note that we've used a `receive` class of function this time around. The `match`
construct allows you to construct a list of potential message handling code and
have them evaluated against incoming messages. The first match indicates that,
given a tuple `t :: (ProcessId, String)` that we will send the `String` component
back to the sender's `ProcessId`. The second match prints out whatever string it
receives.

Also note the use of a 'timeout' (given in microseconds), which is available for
both the `expect` and `receive` variants. This returns `Nothing` unless a message
can be dequeued from the mailbox within the specified time interval.

### Serializable

Processes can send data if the type implements the `Serializable` typeclass, which is
done indirectly by implementing `Binary` and deriving `Typeable`. Implementations are
already provided for primitives and some commonly used data structures.

### Spawning processes on remote nodes

In order to spawn a process on a node we need something of type `Closure (Process ())`.
In distributed-process if `f : T1 -> T2` then

```haskell
$(mkClosure 'f) :: T1 -> Closure T2
```
That is, the first argument the function we pass to mkClosure will act as the closure
environment for that process; if you want multiple values in the closure environment,
you must tuple them up.

In order to spawn a process remotely we will need to configure the remote table
(see the documentation for more details) and the easiest way to do this, is to
let the library generate the relevant code for us. For example (taken from the
distributed-process-platform test suites):

```hasell
sampleTask :: (TimeInterval, String) -> Process String
sampleTask (t, s) = sleep t >> return s

$(remotable ['sampleTask])
```

We can now create a closure environment for `sampleTask` like so:

```haksell
($(mkClosure 'sampleTask) (seconds 2, "foobar"))
```

The call to `remotable` generates a remote table and generates a definition
`__remoteTable :: RemoteTable -> RemoteTable` in our module for us. We can
compose this with other remote tables in order to come up with a final, merged
remote table for use in our program:

```haskell
myRemoteTable :: RemoteTable
myRemoteTable = Main.__remoteTable initRemoteTable

main :: IO ()
main = do
 localNode <- newLocalNode transport myRemoteTable
 -- etc
```

### Stopping processes

Some processes, like the *outer* process in the previous example, will run until
they've completed and then return their value. This is just like IO, and there
is an instance of `MonadIO` for the `Process` monad, so you can `liftIO` if you
need to evaluate IO actions.

The second process, which we spawned locally, will just keep on running forever
though. If a long running process is not what you want, then you can either
dream up some 'shutdown protocol' **or** you can send an exit signal to the
process telling it to stop. Exit signals come in two flavours - those that can
be caught and those that cannot. A call to
`exit :: (Serializable a) => ProcessId -> a -> Process ()` will dispatch an
exit signal to the specified process. These *signals* can be intercepted and
handled by the destination process however, so if you need to terminate the
process in a brutal way, you can use the `kill :: ProcessId -> String -> Process ()`
function, which sends an exit signal that cannot be handled.

#### __An important note about exit signals__

Exit signals in Cloud Haskell are somewhat like asynchronous exceptions in regular
haskell code. You should avoid throwing your own exceptions (an asynchronous exceptions
in particular) in code where possible. Instead, you should terminate yourself, or
another process, using the built-in primitives `exit`, `kill` and `die`.

```haskell
exit pid reason  -- pid to die, reason given is any `Serializable` message
kill pid reason  -- reason is a string!
die reason       -- as 'exit' but kills *us*
```

### Typed Channels

Channels provides an alternative to message transmission with `send` and `expect`.
While `send` and `expect` allow  transmission of messages of any `Serializable`
type, channels require a uniform type. Channels work like a distributed equivalent
of Haskell's `Control.Concurrent.Chan`, however they have distinct ends: a single
receiving port and a corollary send port. We create channels with a call to `newChan`:

```haskell
newChan :: (Serializable a) => Process (SendPort a, ReceivePort a)
```

### Linking and monitoring

Processes can be linked to other processes, nodes or channels. Links are unidirectional,
and guarantee that once the linked object *dies*, the linked process will also be
terminated.
