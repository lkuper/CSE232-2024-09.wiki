# Discussion for: Giuseppe DeCandia et al., "Dynamo: Amazon’s Highly Available Key-value Store" (SOSP 2007)

## Paper overview

[to be filled in by scribes]

## Discussion questions

### Q1

Previously, we read the "Paxos Made Live" paper, which discussed Google's Chubby lock service. Discuss ways in which Dynamo's design principles and implementation differ from Chubby's.

#### Discussion summary for Q1

[to be filled in by scribes]

### Q2

The paper is quite emphatic about the number 99.9.  For example, Section 2.2 of the paper says, "at Amazon, SLAs are expressed and measured at the 99.9th percentile of the distribution".  What is an SLA?  What "distribution" are the authors referring to, and why do we care about the 99.9th percentile specifically?  What would be some alternative ways to express and measure an SLA, and what's wrong with those alternatives (according to the Dynamo authors)?

#### Discussion summary for Q2

[to be filled in by scribes]

### Q3

(related to questions asked by multiple students)

During lecture on Monday, we discussed representing the contents of a shopping cart as a set, and using the set union operation to merge different versions of a shopping cart.  This example is discussed in section 2 of the Dynamo paper:

> For instance, the application that maintains customer shopping carts can choose to “merge” the conflicting versions and return a single unified shopping cart.

Why does this merge need to be handled at the application level instead of at the data store level, i.e., in Dynamo itself?  If an application does *not* provide its own merge mechanism, what does Dynamo do in that case?  What are the pros and cons of handling merges at the application level, versus handling merges at the data-store level?

#### Discussion summary for Q3

[to be filled in by scribes]

### Q4 (optional; if time)

(question contributed by former CSE232 student Bobby Dhillon)

Section 2.3 of the paper states,

> Many traditional data stores execute conflict resolution during writes and keep the read complexity simple [7]. In such systems, writes may be rejected if the data store cannot reach all (or a majority of) the replicas at a given time. On the other hand, Dynamo targets the design space of an “always writeable” data store (i.e., a data store that is highly available for writes) [...] This requirement forces us to push the complexity of conflict resolution to the reads in order to ensure that writes are never rejected.

What types of systems would benefit from being "always readable", with conflict resolution on writes rather than reads? Name a few examples.

#### Discussion summary for Q4, if we get to it

[to be filled in by scribes, if we get to it]


