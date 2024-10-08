# Discussion for: Jim Waldo et al., "A Note on Distributed Computing" (1994)

## Paper overview

[to be filled in by scribes]

## Discussion questions

### Q1: Easy warm-up question

What do Waldo et al. say are the major differences between local computing and distributed computing? Which of these differences do they say is most fundamental, and which do they say is least fundamental?

#### Discussion summary for Q1

[to be filled in by scribes]

### Q2: Has latency gotten better since 1994?

In 1994 (when this paper was published), Waldo et al. wrote:

> The most obvious difference between a local object invocation and the invocation of an operation on a remote (or possibly remote) object has to do with the latency of the two calls. The difference between the two is currently between four and five orders of magnitude, and given the relative rates at which processor speed and network latency speeds are changing, the difference in the future promises to be at best no better, and will likely be worse. It is this disparity in efficiency that is often seen as the essential difference between local and distributed computing.

[Colin Scott](https://colin-scott.github.io/personal_website/about.html)'s ["Latency Numbers Every Programmer Should Know"](https://colin-scott.github.io/personal_website/research/interactive_latency.html) is an interactive tool for exploring latencies of various computer operations between 1990 and 2020.  If we trust Colin's numbers: which latencies have changed a lot in that 30-year span of time, and which haven't changed?  What do you think are the reasons for the change or lack thereof?  Do you think Waldo et al. were correct in their 1994 prediction about the future of latency change?

#### Discussion summary for Q2

[to be filled in by scribes]

### Q3: What does "concurrency" mean?

(question contributed by Gurpreet Dillon)

In page 8 on concurrency, the paper states “distributed objects by their nature must handle concurrent method invocations.” and “since dealing with concurrency can take place only by passing information from one object to another through the agency of the interface.” What does concurrency exactly mean in the context of distributed computing? I understand in local computing, it is the notion of two or more processes going back and forth on a core. In a distributed context, a single component must be handling multiple tasks simultaneously, and then it gets more challenging in a distributed nature where we have more than one component. So is concurrency in distributed systems the idea of a collective group of distributed objects going back and forth between invocations simultaneously, operating as one unit? What is your definition or understanding of concurrency in distributed computing (maybe give an example)?

#### Discussion summary for Q3

[to be filled in by scribes]

### Q4: How might replicated objects reveal that they are replicated?

(question contributed by Jonathan Castello)

In modern (and not-so-modern) systems, *replicated objects* (such as CRDTs, Conflict-free Replicated Data Types) have become popular. These objects exist at many locations ("replicas") in the system, and an application at the same location as a replica may interact with it as if it were a local object. Following the authors' conclusions, this abstraction must be leaky. What are some ways in which the concerns of distributed systems might leak through? (One possible hint: can you *design* such an object as easily as you could a regular local object?)

#### Discussion summary for Q4

When dealing with replication particularly with distributed systems, we might find it difficult to know if the data we are accessing is actually the most updated value. It becomes a problem to manage data dependencies and as such, we must have some sort of robust system to handle these dependencies. Additionally, we need some way to resolve and merge conflicts when they are arise - and in distributed systems, such conflicts will arise often. A final concern is that when designing a global object, we must ensure that they do not reference other objects that are unique to a local machine, rather, global objects must be universal in their pointers. So to address these concerns, we propose a couple different solutions. The first solution is to implement some version control system like git but in the context of distributed systems. We might implement this by abstracting the distributed system as a repository and each machine as a user, such that version history can easily be tied to the contributing machine. Another option may be storing the task tree and lineage for each task as part of the metadata and having this data replicate for every event tied to specific tasks. If we do this, it should be simple to rebuild task lineages from this unique object passed in the metadata and we can determine the exact contributing machines.
