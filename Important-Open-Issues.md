On this page we summarize the most important open issues ("most important" being open to interpretation, of course, but an issue is certainly important if no workaround exists).

* [Messages from the "main channel" as a receivePort](https://github.com/haskell-distributed/distributed-process/issues/62) It is not currently possibly to wait for a monitor notification or a message on a typed channel. Linking does not help because of race conditions.

* Windows support: [ntohl is not available on Windows](https://github.com/haskell-distributed/distributed-process/issues/53) and possibly [multicast does not work on Windows](https://github.com/haskell-distributed/distributed-process/issues/54)

* [We need a way to deal with messages without knowing their (precise) type](https://github.com/haskell-distributed/distributed-process/issues/30)