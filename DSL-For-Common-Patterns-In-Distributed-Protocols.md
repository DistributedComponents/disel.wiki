# DSL For Common Patterns In Distributed Protocols
Two common patterns at the moment recur across the body of examples we have demonstrating the applicability of the DiSeL framework.

  * A *2-way communication channel* in which one end asks a question and waits for the answer, and the other end does some upon receiving the question and computing the answer. In some sense this corresponds to a _remote procedure call_: we are interested in some property of another node, so invoke some code on it to obtain this information.
  * A *1-way communication channel* in which one end notifies the other of some event occurring. In some sense this corresponds to an event-listener pattern.

Setting up an RPC in DiSeL requires a total of *4 separate* transitions to be defined, along with transformations on states, pre- and post-conditions and messages, etc. 

Conceivably we can invent a notation for describing such a system of communication channels, or perhaps just parts of it - and mechanically compute the definitions of the required transitions, lifting the examples size for DiSeL examples a notch.

## Example

As part of the Lease based locking protocol, a resource guarded by a lock must verify the sequence number offered by a client to be the active sequence number. So we can specify this 'transaction' as an RPC, invoked by the resource 'on' the lock.

The resource sends the sequence number provided by the client to the lock, which in turn responds with a boolean indicating whether the two agree.

Alternatively, the resource pings the lock for the current sequence number, and performs the comparison locally. We explore both in what follows:

    IS_ACTIVE : Nat -> Bool {
      client_transition : CState -> Maybe (Nat, Bool -> CState)
      server_transition : Nat -> SState -> Maybe (Bool, SState)
    }
We specify the state transition of the client by a partial function `CState -> Maybe (Nat, Bool -> CState)`, partiality used to model whether the transition is allowed from that particular state, the first component of the tuple is the Nat to send over the channel, and the continuation computes the state upon reception of the answer from the server. The idea is for the client to block upon initiating the RPC, so we can specify the entire transaction from the client perspective in this single specification.

The server side is similar: upon receiving the sequence number, we model whether a given state can handle the message using partiality and compute the response in addition to the updated server state. We give them implementations here:
    
    ResourceState = Idle
                  | PendingWrite Nat NodeID
                  | Rejected NodeID

    CState = Resource {
      value : Nat,
      outstanding_requests : [ResourceRequests],
      state : ResourceState
    }
    
    SState = Lock {
      next_token : Nat,
      held_token : Maybe Nat,
      outstanding_requests : [LockRequests]
    } 

    IS_ACTIVE : Nat -> Bool {
      client_transition : CState -> Maybe (Nat, Bool -> CState)
      client_transition cs = 
        match outstanding_requests cs, state cs with
          | (Update, [t, v], from) \+ oreqs, Idle -> 
              Just (t, \isValid ->
                if isValid
                then cs { outstanding_requests <- oreqs, pending_write <- PendingWrite v NodeID }
                else cs { outstanding_requests <- oreqs, pending_write <- Rejected NodeID }
          | _ -> Nothing

      server_transition : Nat -> SState -> Maybe (Bool, SState)
      server_transition n ss =
        match outstanding_requests ss, held_token ss with
          | (IsActive, [t], from) \+ oreqs, Just t' ->
              Just (t == t', ss { outstanding_requests <- ore's }
          | _ -> Nothing
    } 
