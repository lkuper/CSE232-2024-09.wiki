# Discussion for: Joseph Y. Halpern and Yoram Moses, "Knowledge and Common Knowledge in a Distributed Environment" (JACM, 1990)

## Paper overview

Since the purpose of a distributed system is to coordinate the implementation of some service across multiple locations in space, a system designer must ensure that this coordination is even possible. In particular, if a process in the system is expected to perform an action under some condition dependent on what the other processes are doing, then the process needs to be able to "know" when that condition becomes true.

Unfortunately, each process can only access its own local state, so processes can only make judgments based on their state and not that of the system as a whole. Halpern and Moses classify "knowledge" of a fact in a system based on whether or not a process can deduce that fact from their own local state.

If a fact can be deduced given only the state at *some* individual participant, it is called "someone-knows knowledge"; if it can be deduced at *each* of the participants, it is called "everyone-knows knowledge". However, if a fact can only be deduced given the state at two or more participants, it is called "distributed knowledge": no single participant can deduce that fact, but nonetheless the system taken *as a whole* can be said to know it.

The authors develop this idea using ideas from modal logic, so that for a fact P, "everyone knows P" is *also* a fact that might be deduced. Then properties like "everyone knows that (everyone knows that (everyone knows that P))" also become forms of knowledge. Finally, an extremely strong form of knowledge, called "common knowledge", is introduced: if P is common knowledge, then "everyone knows ... P" is true for any finite number of repetitions of "everyone knows".

The authors develop two thought experiments -- the muddy children problem and the two generals' (or coordinated attack) problem -- to illustrate the importance and, crucially, *impossibility* of achieving common knowledge in an asynchronous distributed system. The muddy children problem motivates the concept of common knowledge by using it resolve an apparent paradox, whereas the two generals' problem showcases the potential utility of common knowledge in distributed systems even as it proves that non-common knowledge cannot *become* common knowledge in a setting where messages may never be delivered. As a result, the authors establish a strong impossibility result in the field of distributed systems.

## Discussion questions

### Q1

In the "muddy children" problem in this paper, when the father arrives and says, "At least one of you has mud on your head", this provides new useful information to the children, even though they all already knew that at least one of them has mud on their head (assuming that more than one does).  How can this be?

Can you think of another situation (in distributed systems or in real life) where a participant in the system can gain new knowledge from the public announcement of a fact they already know?

#### Discussion summary for Q1

[to be filled in by scribes]

### Q2

In section 3 of the paper, the authors discuss a hierarchy of notions of group knowledge. These notions include "distributed knowledge" of a fact G, "someone knows" G, "everyone knows" G, and so on, up to "common knowledge" of G.

Suppose you have a distributed system where process P1 is stuck waiting for a message from process P2, P2 is stuck waiting for a message from process P3, and P3 is stuck waiting for a message from P1.  In what sense (from the hierarchy in section 3) does the group have knowledge of the fact "processes P1, P2, and P3 are deadlocked"?  What if you had a deadlock-detection mechanism by which another process in the system P4 learned of the deadlock?  What if you had a broadcast mechanism by which P4 could announce the deadlock to P1, P2, and P3?  At that point, would "processes P1, P2, and P3 are deadlocked" be common knowledge?

#### Discussion summary for Q2

[to be filled in by scribes]

### Q3

William and Gurpreet want to find a time to play Street Fighter tonight.  Neither of them wants to play unless the other one will be online too. William sends a message to Gurpreet: “How about 7pm tonight?” Gurpreet receives (and delivers) the message and responds to William: “Works for me.” William receives and delivers Gurpreet’s response. William and Gurpreet both know that they are communicating over an unreliable network where messages can be lost.

Does Gurpreet know for sure that William will be online and ready to play at 7pm?  Does William know for sure that Gurpreet will be? Explain your reasoning in both cases and relate it to the paper.

#### Discussion summary for Q3

[to be filled in by scribes]
