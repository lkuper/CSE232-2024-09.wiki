# Discussion for: Leslie Lamport, "Paxos Made Simple" (2001)

## Paper overview

[to be filled in by scribes]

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

[to be filled in by scribes]

### Q3

(question contributed by Neili Hu)

In section 2.4, the author uses a distinguished proposer to get rid of an infinite proposing loop. However, if using a distinguished proposer, why not only use one proposer at the start?

#### Discussion summary for Q3

[to be filled in by scribes]

### Q4 (optional; if you have time)

(question contributed by Gurpreet Dillon)

In the preparation phase of the Paxos Algorithm, what if a proposer fails right before it receives all the promises from the majority of acceptors? What will this group of acceptors do in this case? What if in the accept phase, the proposer fails before it could send out all accepts to the majority of acceptors?

#### Discussion summary for Q4 (optional; if we get to it)

[to be filled in by scribes, if we get to it]
