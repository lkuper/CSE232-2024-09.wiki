# Discussion for: Jeffrey Dean and Sanjay Ghemawat, "MapReduce: Simplified Data Processing on Large Clusters" (OSDI 2004)

## Paper overview

[to be filled in by scribes]

## Discussion questions

### Q1

Section 3.3 of the paper discusses how MapReduce handles crash faults.  When discussing master failure, the authors claim that "given that there is only a single master, its failure is unlikely".  Why does this make sense?  Doesn't it contradict what we've said about fault tolerance up until now in the course?

#### Discussion summary for Q1

[to be filled in by scribes]

### Q2

(question contributed by Inje Kim)

Why does MapReduce re-execute failed tasks rather than checkpointing intermediate results?

#### Discussion summary for Q2

[to be filled in by scribes]

### Q3

Sorting with MapReduce seems to require very little code.  The paper explains that a MapReduce sort implementation was able to beat a well-known benchmark for sorting a terabyte of data, using a very short map function and a reduce function that is merely the identity function.  How is this possible, and by what mechanism in MapReduce does the sorting actually get done?

#### Discussion summary for Q3

[to be filled in by scribes]

### Q4 (optional; if you have time)

(two related questions, contributed by Prathamesh Khole and Jonathan Castello)

If there is only one map worker and one reduce worker along with a master, does MapReduce perform comparably to a sequential execution of the algorithm or is it much worse?

The distributed MapReduce system described in this paper requires a fair amount of orchestration in order to shuttle data around and execute tasks on the right machines. Qualitatively, how large of a dataset do you think you'd need to have before this system becomes worth using? What bottlenecks might exist on a single-node map/reduce implementation that the distributed system is able to overcome?

#### Discussion summary for Q4 (optional; if we get to it)

[to be filled in by scribes, if we get to it]

