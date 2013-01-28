This repository contains work developed towards a new implementation
of a distributed computing interface, where lightweight processes
communicate with one another through explicit message passing rather
than shared memory.  The modules contained are intended to provide
functionality for distributed computing, using the model described in
[Towards Haskell in the Cloud](http://research.microsoft.com/en-us/um/people/simonpj/papers/parallel/remote.pdf)
where Haskell is used to provide computation across nodes that share
data only through message passing.


Getting Started
---------------

The Well-Typed blog has a nice introductory post about Cloud Haskell
[here](http://www.well-typed.com/blog/68), which is a good place to start.

The [[Getting-Started]] wiki page also attempts to provide a gentle introduction
to programming using the distributed-process library. That guide is however, a
*work in progress*, so expect to need the documentation alongside it.

The best place to start learning about Cloud Haskell in more detail is the
[[Overview]] wiki page. If you were using the previous implementation of
Cloud Haskell (the *remote* package) then the [[New-backend-and-transport-design]]
wiki page might help.

There are also numerous demo applications in the distributed-process-demos
subdirectory and a number of other great articles on the
[Well-Typed blog](http://www.well-typed.com/blog/) describing most of these
demo applications in detail.


Getting Help
------------

If the documentation doesn't answer your question, queries about Cloud Haskell
can be directed to the Parallel Haskell Mailing List
(parallel-haskell@googlegroups.com), which is pretty active. If you think
you've found a bug, or would like to request a new feature, please visit the
[Github Issue Tracker](https://github.com/haskell-distributed/distributed-process/issues)
and submit a bug.


Getting Involved
----------------

If you're interested in hacking Cloud Haskell then please read the
[[Contributing]] wiki page. Additional help can be obtained through the
[Developers Forum/Mailing List](https://groups.google.com/forum/?fromgroups=#!forum/cloud-haskell-developers)
or Parallel Haskell mailing list.

There is a [[Maintainers-Guide]] for those who're actively committing to the project.

LICENSE
-------

The projects that make up Cloud Haskell are all distributed under a BSD-3 license.
