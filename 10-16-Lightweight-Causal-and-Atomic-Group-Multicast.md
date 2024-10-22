# Discussion for: Kenneth Birman, André Schiper, and Pat Stephenson, "Lightweight Causal and Atomic Group Multicast" (TOCS, 1991)

## Paper overview

This paper addresses the problem of efficiently delivering messages in distributed systems while maintaining causal and total ordering guarantees, which are crucial for ensuring consistency and reliability in group communications. The key contribution is the design of two multicast protocols (CBCAST for causal ordering and ABCAST for total ordering.) These protocols, developed as part of the ISIS toolkit, support virtually synchronous process groups and scale well in systems with multiple overlapping groups. By using vector clocks to track causality and a flush mechanism to manage group changes, the protocols achieve fault-tolerant, ordered message delivery with minimal overhead. However, as the number of groups and processes grows, managing vector clocks could introduce performance challenges.

## Discussion questions

### Q1

(question contributed by former CSE232 student Kyle Oda)

CBCAST ensures causal delivery, while ABCAST ensures totally-ordered delivery *and also* causal delivery.  What are some scenarios in which we would prefer to use ABCAST over CBCAST?

#### Discussion summary for Q1

CBCAST ensures causal ordering but may deliver concurrent messages in different orders across nodes. In scenarios requiring a consistent message order, ABCAST is preferred. For example, in a banking system, concurrent transactions must be applied in the same order to ensure consistency. Or, in a group chat, messages like "Let's meet at the coffee shop" and "Let's meet at the library" must be delivered in the same order to all participants to avoid confusion. ABCAST guarantees this total order, making it more suitable for such cases. Last, as a general class of examples, any Lamport-style replicated state machine would benefit from ABCAST, since replicas would typically diverge if their input symbols were applied in different orders.

### Q2

In class last time, we defined totally-ordered message delivery like this: Given messages m1 and m2, if any process delivers m1 followed by m2, then all processes delivering both messages deliver m1, then m2.

In the paper, where and how do Birman et al. formalize this definition?  Which aspects of Birman et al.'s version of the definition match up with the definition we gave in class, and which do not?

#### Discussion summary for Q2

The paper formalizes this definition on page 279 of the publication (page 8 of the PDF). The authors give two properties: a causal ordering property upheld by CBCAST, and a total ordering property upheld additionally by ABCAST. Taken alone, the authors' formalization of the total ordering property aligns with the definition we discussed in class, where if any process delivers messages m1 and m2 in a particular order, all other processes must deliver them in the same order. However, there is a difference: in the paper, the definition of ABCAST applies only to messages sent to the same group, adding a constraint that was not explicitly present in our class definition. Additionally, their definition is more formalized with additional restrictions and parameters to account for group membership and message contexts.

On the other hand, the actual total order constructed by ABCAST is stronger than the total order property alone would suggest. Under normal circumstances, this property would admit a delivery order that *disagrees* with the order of send events, as long as the order of delivery is consistent across all processes. The total order constructed by ABCAST, however, enforces that the order of delivery events must correspond with the order of delivery events -- and they are quite clear about this causal total order being one of their contributions! In other words, achieving a "total order" is not the end-all, be-all of message ordering. Sometimes it matters *which* total order you get!

### Q3

The CBCAST protocol does the "usual vector clock thing" of merging the received vector clock (VC) with the local VC by taking their *pointwise maximum* whenever a message is delivered, and then updating the local VC to this new, merged value.  This happens in step (3) of the protocol in section 5.1, which says that the local VC is updated "in accordance with the vector time protocol from Section 4.3."  Turning to section 4.3, the pointwise maximum computation happens in step (4) of the protocol described there.

However, a small optimization to this protocol is possible: you can just increment the value of the message sender's index in your local VC, rather than taking the pointwise maximum of the received VC and the local VC.  First, why is this safe to do?  Second, if you don't need to merge the received VC with the local VC, why do you need to bother to include a VC at all?

#### Discussion summary for Q3

**(1) Why is this safe to do?**
It is safe because the delivery condition tells us so! When we deliver a message, the delivery condition says that all of its timestamps, except for that at the sender's index, are less than our own; and that at the sender's index is greater by exactly one! When we take the pointwise max of our VC with the message's VC, we know that our timestamps will win at most indices, so we don't need to change those; only the sender's timestamp value will win, and we only have to add one to obtain it from ours.

**(2) If you don't need to merge the received VC with the local VC, why do you need to bother to include a VC at all?**
Even if the pointwise maximum computation isn’t required, the VC must still be included in the message because the receiving process needs it to verify causal relationships. The VC allows the receiving process to determine whether the message respects causality and if there are any other pending messages that must be delivered first. It ensures that messages are delivered in the correct causal order and helps guarantee eventual delivery, assuming the system’s liveness properties hold.
