# Deconstruction of the Paxos consensus-building algorithm

*"We can allow multiple proposals to be chosen, but we must guarantee that all chosen proposals have the same value."* — Leslie Lamport

## Core of the algorithm - Guarantee of convergence

The above statement by Leslie Lamport forms the basic premise of the algorithm. The system can choose to have several rounds of proposals, but it must eventually converge to the same accepted value.

Let's first introduce three key roles involved in the algorithm that the collection of processes involved in the algorithm can assume:

1. *Proposers* propose a round, an election, or a proposal. From here on, I'll use the term proposal.
2. *Acceptors* accept a proposal made by a proposer. When a majority of acceptors accept a proposal, the proposer selects a value for that proposal.
3. *Learners* get to know of the value after it is accepted.

All three of these roles could be assumed by the same set of processes or by three non-overlapping sets of processes, or there may be an overlap. For the purpose of this article, let's assume that there are three non-overlapping sets of processes.

It is also important to clarify that a majority of acceptors chooses a proposal and the same majority accepts a value from a proposer.

The nature of the system is distributed. The story starts where a majority of acceptors has accepted a value. Just because a consensus is built in part of the system doesn't mean that the consensus is built in the entire system. The system has to make sure that two states of consensus with different accepted values are not built.

Once a chosen proposal has a value, then all the higher-numbered proposals that are chosen have the same value. That is to say that once a consensus is built within a majority, that consensus cannot be challenged or modified; it can only be communicated to the rest. The system MUST guarantee it. Proposers and acceptors are the two roles which guarantee it.

If a chosen proposal has a value v, then all the higher-numbered proposals that are accepted by acceptors have the same value. Once a consensus is built:

1. The acceptors which were part of the initial consensus cannot change the decision on the accepted value v.
2. The acceptors not part of the initial consensus cannot accept a value other than v.

Let's say a new proposer conducting one of the higher-numbered proposals after consensus was reached finds a new value to be accepted by an acceptor that was not part of the set of acceptors that reached the initial consensus. If this were to happen, then it would violate the system guarantee. This means that after a consensus is reached, any proposer, whether different from the one involved in the initial consensus or the same one, conducting a higher-numbered proposal MUST choose the previously accepted value.

In formal terms, as stated in the paper in the reference, if a proposal with a value v was chosen, then all the higher-numbered proposals issued by any proposer have value v.

This is to say that in a chosen higher-numbered proposal after consensus is reached in a part of the system, the proposer finds a way to determine the accepted value to send to the acceptors in the majority.

## Reaching initial consensus

Reaching initial consensus is fault tolerant. We have to acknowledge that one of the use cases in which a consensus process triggers is when there is a disturbance in part of the system or when the entire system is not functioning properly.

The fault tolerance is guaranteed in some ways across the two phases: Prepare and Accept.

The Paxos consensus algorithm may go through multiple rounds of proposals before the initial consensus is built within the majority of the processes. As the rounds happen, some processes may have a different accepted value than a few other processes, and the majority still hasn't decided on one value. This may happen due to inconsistency in communication between the *Prepare* and *Accept* phases. The *Prepare* phase completes with a majority choosing a proposal, but during the *Accept* phase the chosen value does not reach the same majority.

During one of the higher-numbered proposals sent in the *Prepare* phase, if the majority held on to multiple accepted values from previous proposals, each node in the majority sends the accepted value in the highest-numbered proposal from the previous proposals, if any, in the response to the proposer.

![Animation of three proposals and five acceptors: proposal 3 adopts Y, the value from the highest-numbered accepted proposal](images/paxos-prepare-phase.gif)

It is also possible that while the acceptors were waiting for the proposals to arrive or the decisions on those proposals to arrive, the Paxos algorithm moved on to conduct the next round of proposals. When this happens, acceptors ignore all the previous proposals or any pending decisions on the previous proposals.

It may happen in the Prepare phase that when an acceptor receives a request with a proposal number less than what the acceptor saw last, it will ignore the request.

![Animation: acceptor A2 ignores a delayed prepare request 1 because it already promised proposal 2](images/paxos-old-prepare-ignored.gif)

The acceptor will also ignore the request in the Accept phase if the request to accept a value was for a proposal number less than what it saw last.

![Animation: acceptor A2 ignores a delayed accept request for X because it already promised proposal 2](images/paxos-old-accept-ignored.gif)

## References

1. Leslie Lamport, [Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
