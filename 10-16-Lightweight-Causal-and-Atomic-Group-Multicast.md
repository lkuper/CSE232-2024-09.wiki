# Discussion for: Kenneth Birman, André Schiper, and Pat Stephenson, "Lightweight Causal and Atomic Group Multicast" (TOCS, 1991)

## Paper overview

[to be filled in by scribes]

## Discussion questions

### Q1

(question contributed by former CSE232 student Kyle Oda)

CBCAST ensures causal delivery, while ABCAST ensures totally-ordered delivery *and also* causal delivery.  What are some scenarios in which we would prefer to use ABCAST over CBCAST?

#### Discussion summary for Q1

[to be filled in by scribes]

### Q2

In class last time, we defined totally-ordered message delivery like this: Given messages m1 and m2, if any process delivers m1 followed by m2, then all processes delivering both messages deliver m1, then m2.

In the paper, where and how do Birman et al. formalize this definition?  Which aspects of Birman et al.'s version of the definition match up with the definition we gave in class, and which do not?

#### Discussion summary for Q2

[to be filled in by scribes]

### Q3

The CBCAST protocol does the "usual vector clock thing" of merging the received vector clock (VC) with the local VC by taking their *pointwise maximum* whenever a message is delivered, and then updating the local VC to this new, merged value.  This happens in step (3) of the protocol in section 5.1, which says that the local VC is updated "in accordance with the vector time protocol from Section 4.3."  Turning to section 4.3, the pointwise maximum computation happens in step (4) of the protocol described there.

However, a small optimization to this protocol is possible: you can just increment the value of the message sender's index in your local VC, rather than taking the pointwise maximum of the received VC and the local VC.  First, why is this safe to do?  Second, if you don't need to merge the received VC with the local VC, why do you need to bother to include a VC at all?

#### Discussion summary for Q3

[to be filled in by scribes]
