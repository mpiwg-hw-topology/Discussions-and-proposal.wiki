Meeting Agenda
================

Discussion around the MPI Graph Functions

Participants
============

* Guillaume Mercier (Bordeaux-INP/Inria)
* Jean-Baptiste BESNARD (ParaTools)
* Shinji Sumimoto (Fujitsu)
* Julien Jaeger (ParaTools)

Summary
========

We started the meeting with a discussion of the distance function idea, insisting that it was an interesting track to pursue.
Then the discussion shifted to the existing Topology functions which are numerous, in particular, we asked what could be done with the existing components.

MPI Topology
------------

Guillaume asked is the reorder in the graph creation routines could be described as exposing topological characteristics, for example, may this command outline that the reorder is to be done with topological constraints (as an advice to implementors). There was also a question relative to the "reorder" parameters in this call, we were wondering if there were cases where it would not be of interest to reorder.

Should there be an MPI_Topo_remap function to embed the logical topology into the physical one? Is this process part of the MPI_Graph_XX constructors?


Comm World Topology
-------------------

We asked ourselves up to which extent COMM_WORLD may have a topology "out of the box" when starting the application. More specifically, Chapter 7 makes a distinction between Virtual and physical mapping but there are cases where the virtual allocation obeys to a predetermined topology -- as shown by Shinji. As a consequence could we allow COMM_WORLD to be created with topology attributes? In particular, we would like to enable the topology getters from Section 7.5.5 to be operative on COMM_WORLD in the sense that COMM_WORLD may have a topology and that if so it is a physical one.

Organization
------------

Edgar Leon and Brice Goglin have scheduled their respective presentations on MPI_Bind and Netloc.

Face To Face
------------

We started discussing of the F2F presentation. We should start a shared slide deck to start iterating openly on the presentation.

Todo
========

We agreed that Chapter 7 is to be read carefully.