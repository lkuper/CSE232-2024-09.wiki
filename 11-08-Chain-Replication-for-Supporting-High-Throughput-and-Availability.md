# Discussion for: Robbert van Renesse and Fred B. Schneider, "Chain Replication for Supporting High Throughput and Availability" (OSDI 2004)

## Paper overview

[to be filled in by scribes]

## Discussion questions

### Q1

Figure 2 of the [RADOS paper](https://ceph.io/assets/pdfs/weil-rados-pdsw07.pdf) illustrates a replication technique called *splay replication*, used in the RADOS storage service, which is a kind of hybrid of primary-backup replication and chain replication. How does splay replication differ from both chain replication and primary-backup replication?  What advantage does it offer?  Is there a downside?

#### Discussion summary for Q1

[to be filled in by scribes]

### Q2

The paper says, "Our current prototype is intended primarily for use in relatively homogeneous LAN clusters."  Why does the paper include this caveat?  "Relatively homogeneous LAN clusters" as opposed to what?  Explain your reasoning.

#### Discussion summary for Q2

[to be filled in by scribes]

### Q3

(question contributed by Chaeeun Kim)

This paper describes how the tail node serves all read operations to maintain linearizability. Why is it important for the tail node to handle all read requests, and how does this contribute to the consistency guarantees offered by Chain Replication? Would it be possible for other nodes in the chain to handle reads without compromising these guarantees?

#### Discussion summary for Q3

[to be filled in by scribes]

### Q4 (optional; if you have time)

Section 3 of the paper says:

> Note that some redundant computation associated with the *t*-1 servers is avoided in chain replication because the new value is computed once by the head and then forwarded down the chain, so each replica has only to perform a write. This forwarding of state changes also means update can be a non-deterministic operation -- the non-deterministic choice is made once, by the head.

This approach is known as _passive replication_: compute the result of an operation on one replica, and then forward the result of the operation to other replicas.  A alternative would be to forward the actual operation to be done and then do the computation individually on each replica. This alternative approach is known as _active replication_.

Under what circumstances do you think passive replication would be better?  Under what circumstances would active replication be better?  Discuss with your group.

#### Discussion summary for Q4 (optional; if we get to it)

[to be filled in by scribes, if we get to it]
