# Discussion for: Leslie Lamport, "Paxos Made Simple" (2001)

## Paper overview

When implementing a replicated state machine, it is critical that every replica agrees on the order and content of every step taken by that machine. Some solutions to this problem (like the one described by Leslie Lamport in his original paper on logical clocks and replicated state machines) allow all replicas to commit actions to be performed by the machine, and only coordinate the order of application of those actions. However, it is then impossible for one replica to rescind an action if it discovers that an incompatible or undesirable action from another replica has been ordered earlier than its action.

This paper (also written by Lamport!) recapitulates an alternative approach (the titular Paxos algorithm) to replicated state machines that avoids this problem. Paxos is built on top of a core "synod" consensus algorithm (although the name “Paxos” tends to refer to core as well as the replicated ledger built atop it), avoiding this issue by ensuring that, of all of the proposed actions, at most one of them is chosen during any individual round of proposals. Unfortunately, this algorithm has historically been seen as complex, difficult to understand, and -- most critically -- difficult to implement correctly. As a result, this paper attempts to explain Paxos "in plain English" in order to appeal to a broader audience.

## Discussion questions

### Q1

Take a couple minutes (no more than two or three) to skim through [the
original Paxos
paper, "The Part-Time Parliament"](https://lamport.azurewebsites.net/pubs/lamport-paxos.pdf) that
predated "Paxos Made Simple". Why do you think this paper was
considered so hard to understand that it warranted a simpler rewrite?

#### Discussion summary for Q1

The original Paxos paper, The Part-Time Parliament, was considered difficult to understand because it relied heavily on narrative and storytelling, representing Paxos as a group of islands governed by a part-time parliament. This approach distracted from the core algorithm and made the content harder to follow. The paper prioritized theoretical correctness, using complex proofs and fictional characters rather than objective variables, which added to the confusion for readers without a strong background in discrete math. Furthermore, the extensive use of Greek letters, symbols, and terminology, as well as names that were difficult to pronounce, compounded the difficulty. Additionally, readers felt that the paper’s length and lack of an initial summary or clear explanation of the algorithm made it harder to extract the key ideas, leaving them feeling lost in the metaphor rather than understanding the conceptual contributions.

### Q2

In section 2.4 of the paper, Lamport writes, "It’s easy to construct a scenario in which two proposers each keep issuing a sequence of proposals with increasing numbers, none of which are ever chosen." Try to draw a Lamport diagram illustrating such a scenario.

#### Discussion summary for Q2

This type of scenario where two proposers are competing to obtain a consensus from the acceptors can happen in the following manner:

* Let P1 and P2 be two proposers trying to achieve a consensus through an acceptor A1
* P1 sends a prepare(3) message to A1, to which A1 responds with promise(3), now A1 has promised to ignore messages with a number lower than 3.
* Now before P1 can send the accept(3, ‘true’) message to A1, another proposer P2 sends a message prepare(2) which is ignored by A1 since 2 < 3.
* Since P2’s previous message was ignored, now P2 sends a new prepare message prepare(4) with a higher proposal number than before, this time since 4 > 3, the acceptor A1 does not ignore the message, and replies with promise(4), and P2 now prepares to send the accept(4, ‘true’) message.
* But again before P2 can send this accept message to A1, P1 sends its accept(3, ‘true’) message to A1 but now since 3 < 4, this message gets ignored as promised by A1. So, since P1 does not get an acknowledgement from A1, due to this it restarts its process again by sending a new prepare message with a higher proposal number than before prepare(5, ‘true’).
* Now, again since 5 > 4 (earlier promised number by A1), A1 promises to ignore messages with proposal number less than 5. Now when P2 sends it an accept message as accept(4, ‘true’) it gets ignored by A1 since 4 < 5, and now P2 restarts the process again by incrementing the proposal number to 6, and sends a prepared message prepare(6, ‘true’) to A1.
* The above steps would continue infinitely as none of the proposers would be able to reach the acceptance phase and achieve consensus, since the other proposer would force it restart its consensus process all over again.

During the discussions three groups came up with 3 diagrams representing the above scenario as follows (some of these diagrams involve more than 1 acceptors however the set of events leading to the infinite set of prepare messages by proposers is overall similar):

![Diagram_1](https://drive.google.com/uc?id=1AKQ7yJ6I93zx5wdchPDHbOZnSAJWKrkY)
![Diagram_2](https://drive.google.com/uc?id=19sH9xNr4Gek6QtKoUk3fEwEs8aNqEgUy)
![Diagram_3](https://drive.google.com/uc?id=1VADndDoe5nIKe6aBCXOUQIGs4DL2bq6Q)

### Q3

(question contributed by Neili Hu)

In section 2.4, the author uses a distinguished proposer to get rid of an infinite proposing loop. However, if using a distinguished proposer, why not only use one proposer at the start?

#### Discussion summary for Q3

While the use of one proposer for the Paxos algorithm might resolve the conflict of infinite prepare messages between multiple proposers, the idea of having multiple proposers or a distinguished proposer (chosen from a list of possible proposers) is to increase the fault tolerance of the algorithm, and using only one proposer would result in having a single point of failure, thus making it less fault tolerant.

Also, having one proposer alone would nullify the purpose of Paxos algorithm, as after the failure of the proposer the algorithm would just stop working. The idea of multiple proposers or distinguished proposers (elected or chosen from a list of proposers) helps overcome this problem.

### Q4 (optional; if you have time)

(question contributed by Gurpreet Dillon)

In the preparation phase of the Paxos Algorithm, what if a proposer fails right before it receives all the promises from the majority of acceptors? What will this group of acceptors do in this case? What if in the accept phase, the proposer fails before it could send out all accepts to the majority of acceptors?

#### Discussion summary for Q4 (optional; if we get to it)

If a proposer fails right before it receives all the promises, safety isn’t impacted (doing nothing is always safe), but liveness may suffer. If another proposer comes along and makes a proposal, it will learn about the ongoing proposal and potentially just choose a higher proposal number, allowing the protocol to continue. If the distinguished proposer fails, however, we now have the problem of distinguishing another proposer.