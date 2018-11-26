Raised for discussion Dec 2018, by Tim Watson

## Motivation

There are several motivating factors behind redesigning Cloud Haskell, some of the technical and some commercial. This document will examine the reasons why I feel we should redesign, and outline my proposals.

## Technical Drivers

### Fluid GHC ecosystem surrounding distributed programming

The ongoing development of compiler + runtime capabilities for passing static values, as well as that of community maintained libraries handling serialisation (viz binary vs. cereal vs. cborg) makes for a rapidly moving landscape. Having the ability to plug in a serialisation layer would make it far easier to experiment with different options, and would give us a useful place to isolate general features such as caching deserialised values, logging failed deserialisation activities (e.g. calls to `unclosure` or `deRefStatic` that have failed), and so on.

Currently the choice is made at the distributed-process level, where we are bound to rank1dynamic, distributed-static, and binary.

### Performance

There are numerous areas where performance suffers considerably under the current implementation of Cloud Haskell. These include (but are probably not limited to)

#### Networking

There are some very tricky technical issues in this space. See for example, [here](https://github.com/haskell-distributed/distributed-process/issues/204), [here](https://github.com/haskell-distributed/distributed-process/pull/199), [here](https://github.com/haskell-distributed/distributed-process/issues/204), [here](https://github.com/haskell-distributed/distributed-process/issues/206), and [here](https://github.com/haskell-distributed/distributed-process/issues/197).

* High likelihood of space leaks if you want ordering guarantees (since every interaction between two processes requires us to hold open a lightweight connection in order to do this) 
* Blocking behaviour in the transport layer can bring the whole system to a halt (!)
* Heartbeats would consistently make the CH layer simpler to reason about in the remote case, but it's difficult to know at which layer to introduce these

#### Bottlenecks in the local node control plane

### Awkwardness of adopting Erlang's type insensitive approach to messages in Haskell

Cloud Haskell code looks, well, odd, from a Haskell programmer's perspective. The insensitivity to types which is at the core of Erlang's `receive` and pattern matching approach, makes Cloud Haskell program's feel oddly out of place with other libraries. In particular, it is awkward (at best) to write Cloud Haskell code that composes well.

Once the handling of types, rules for invalid message types, mailbox handling semantics, and other aspects of writing a _Plain Old Process_ were packaged up by layering [distributed-process-client-server]() on top of distributed-process, it was relatively easy to write a more Haskell-ish API for building actors, in [distributed-process-fsm](https://hackage.haskell.org/package/distributed-process-fsm-0.0.1/docs/Control-Distributed-Process-FSM.html). This does allow for the actor definition to look quite reasonable:

```haskell
switchFsm :: Step State StateData
switchFsm = startState
         ^. ((event :: Event ButtonPush)
              ~> (  (On  ~@ (set_ (+1) >> enter Off)) -- on => off => on is possible with |> here...
                 .| (Off ~@ (set_ (+1) >> enter On))
                 ) |> (reply currentState))
         .| ((event :: Event Stop)
              ~> (  ((== ExitNormal) ~? (\_ -> timeout (seconds 3) Reset))
                    {- let's verify that we can't override a normal shutdown sequence... -}
                 .| ((== ExitShutdown) ~? (\_ -> timeout (seconds 3) Reset))
                 .| ((const True) ~? stop)
                 ))
         .| ((event :: Event Check) ~> reply stateData)
         .| (event :: Event Reset)
              ~> (allState $ \Reset -> put initCount >> enter Off)

-- or for example
genFSM :: SendPort () -> Step State ()
genFSM sp = initState Off ()
       ^. ( (whenStateIs Off)
            |> ((event :: Event ()) ~> (always $ \() -> postpone))
          )
       .| ( (((pevent 100) :: Event State) ~> (always $ \state -> enter state))
         .| ((event :: Event ()) ~> (always $ \() -> (lift $ sendChan sp ()) >> resume))
          )
       .| ( (event :: Event String)
             ~> ( (Off ~@ putBack)
               .| (On  ~@ (nextEvent ()))
                )
          )
```

### Complexity and difficulty in consistent and reliable testing

* Proper Integration testing requires nodes running in separate OS processes
* Difficult to use a proper model based testing approach
* Invariants cannot easily be specified statically (using types)

I would like to use semi-formal verification for Cloud Haskell, supplemented with integration testing that utilises multiple *real* nodes (i.e. separate OS processes, better still, separate machines), and obviously unit testing. I want to test the Cloud Haskell code this way, but also offer this as a framework for testing programs built on top of Cloud Haskell. 

Doing this properly will mean making the points at which control flow departs from the calling thread pluggable. Currently approaches seem to involve writing your code in a different monad, as exemplified by [quickcheck-state-machine-distributed](https://github.com/advancedtelematic/quickcheck-state-machine-distributed/blob/master/test/TicketDispenser.hs#L147) for example, or having to expose low level concurrency primitives (as in [deja-fu](http://hackage.haskell.org/package/dejafu-1.11.0.3/docs/Test-DejaFu.html), for example), which won't allow for easily testing code much higher up the stack.

Making the control flow plane pluggable would allow us to easily inject a deterministic scheduler, such that we can use quickcheck to verify against a model as per [quickcheck-state-machine-distributed](https://github.com/advancedtelematic/quickcheck-state-machine-distributed), but just as the concurrent package provides a context in the form of MonadConc, which [Deja Fu](http://hackage.haskell.org/package/dejafu-1.11.0.3/docs/Test-DejaFu-Conc.html#t:ConcT) takes advantage of (providing ConcT as a convenience to allow for testing all kinds of concurrent code), we can provide a similar abstraction.

This leads us nicely on to...

### The desire for different concurrency semantics



* Difficulty utilising where architectures also employ different approaches to concurrency & distribution
* Interweaving of the network layer and local node control plane