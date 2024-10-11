# Discussion for: Reinhard Schwarz and Friedemann Mattern, "Detecting Causal Relationships in Distributed Computations: In Search of the Holy Grail" (_Distributed Computing_, 1994)

## Paper overview

[to be filled in by scribes]

## Discussion questions

### Q1

(question contributed by former CSE232 student Reese Levine)

In Figure 1 of the paper, events `e_12` and `e_13` are message sends, while `e_21` and `e_22` are message receives. Notice that from the perspective of `P_2`, the messages were received (and possibly delivered) in an opposite order than they were sent. Are there scenarios where we might want to allow messages to be delivered "out of order" like this?

#### Discussion summary for Q1

[to be filled in by scribes]

### Q2

(question contributed by Jonathan Castello)

The vector clock discussed in this paper tracks one integer for every participant. However, some systems allow participants to leave the system and new participants to join. (This is called, for some reason, the "view change" problem.) What obstacles does this pose for using logical clocks? Do you have any ideas for working around those obstacles?

#### Discussion summary for Q2

[to be filled in by scribes]

### Q3

(question contributed by Neili Hu (with some rephrasing from Lindsey))

In section 1.2, the authors write that one application of causality is "determining consistent recovery points" of distributed executions. Why is causality important for determining recovery points?  When recording a snapshot of a distributed execution that could be used for failure recovery, how might things go wrong if we don't take causality into account?

#### Discussion summary for Q3

[to be filled in by scribes]
