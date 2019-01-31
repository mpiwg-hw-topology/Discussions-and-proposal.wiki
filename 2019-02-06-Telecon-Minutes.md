Hardware Topology WG 23/01/19


Participants:
* Guillaume Mercier
* Shinji Sumimoto
* Julien Adam
* Hugo Taboada
* JB Besnard


Topic: Explicit query interface through groups

Guillaume presented the query interface based on groups and proposed by Geoffroy Vallée. This interface aims at providing a new query function based on URIs to produce several groups which can then be used to create new communicators. In addition to this proposal, a query function to retrieve a dist-graph topology was presented.

This approach was contrasted with the two previous studied by the WG:

* Hsplit and the implicit model
* Attaching a topology to existing communicators

It has been judged that this proposal was clearly to be pursed and that its summarizing aspect was indicating that it might in fact be a simpler proposal to pursue, unifying query and implicit models. There was then some comments on the approach:
* Scalability of groups which are often only arrays of ints if used for inter-node, but nothing prevents some use of range encoding for example.
* What happens if the runtime does not support topology (or does not want to) what is the default, should it be COMM_WORLD ?
* The K is one of the rare machine using topologies in MPI and it is not acceptable that the cartesian model is not included in the proposed topology representations. Particularly given that MPI already does it through the existing graph topology
* There should be a minimum of new functions and the new topo getters from groups may benefit from the use of MPI_Handles in the whole topology interface of MPI so that a topology can be attached indifferently to a group and a communicator

The discussion concluded on future meetings with the will of working among HW topo participants on a proposal backed by an actual implementation. This implementation of the group-based model is anticipated in the next few weeks. On a more general approach, Guillaume insisted on his vision of the WG which is here to provide solutions to the forum through a work of its participants as a colloquial model — integrating feedback from the forum as much as possible. In addition it is clear that if someone is willing to provide input he is more than welcome in the WG. This is the best way to dodge some potential blocking opinions in plenary as seen on other topics. We agreed that if someone strongly disagrees he should participate in the WG as otherwise we are bound to head nowhere.
