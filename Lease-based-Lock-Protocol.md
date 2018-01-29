# High-Level Problem Description

We want to have a 'resource' (say, a memory cell with read and write) take part in a distributed system. We want to control races on this resource by means of mutual exclusion. A traditional shared memory approach is a locking mechanism, but a traditional lock doesn't quite carry into the distributed paradigm, cf. ["How to do distributed locking"](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html) by Martin Kleppmann.

Instead the solution is to introduce a lease-based locking mechanism.

The challenge, from a DiSeL perspective is to see if such a scenario can be built, and to what extent it could be built by _composing_ existing, separate protocols for a resource and a locking mechanism.

# Resource Protocol

# Lock Protocol