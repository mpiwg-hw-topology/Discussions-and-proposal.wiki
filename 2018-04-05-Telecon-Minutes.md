Meeting Agenda
==============

Machine Topology and the Query Model

Participants
============

* Shinji Sumimoto
* Jean-Baptiste Besnard

Summary
=========

Recall of Ongoing Tracks and Developments
-----------------------------------------

We went through the enclosed set of [slides](https://github.com/mpiwg-hw-topology/hw-topology-issues/blob/master/HW-WG-050418.pdf) based on the wiki-page and unfolded with a relatively general point of view the idea of the query approach, considering these points:

* We want to expose the actual topology
* We want to expose a distance semantic based on coordinates
* Our first approach is MPI-T

In a second time some slides were dedicated to the third pillar, the "launch":

* We observed that launching is not a simple problem and that it spans several components
* Lastly Jean-Baptiste introduced a problem he encounters when launching MPI processes which are in an isolated network (no PMI) for containers/VMs

These slides led to discussions relative to the interest of exposing these coordinates, particularly when considering the multiple topologies an MPI program has to face:

* Machine / Network topology
* Allocation topology (may not be regular)
* Actual communication pattern which is arbitrary

The Fujitsu Approach
--------------------

In the light of the discussions, Shinji described how Fujitsu MPI has dedicated "FJMPI_" calls to query the topology and particularly process coordinates. 
It appeared that such functions being implemented in a production machine would be of high interest for the WG as an alternative model for the query approach currently envisioned solely through MPI-T.
One point which is of high interest is the ability to allocate "machine slices" obeying to a given topology, this allows MPI to emit assumptions in terms of ranks' relationship and this is what we
are willing to explore next -- determining what is the best manner of exposing it.

We considered that the MPIX functions used by Fujitsu MPI should be the object of a ticket to be proposed to the standard with the goal of fuelling discussions around how the MPI rank space should be "shaped".

