Date
====

Friday 03/17/18, 17h GMT+1 for 1 hour

Meeting Agenda
==============

Hardware Topology Meeting Organization

Participants
============
* Julien Adam 
* Jean-Baptiste Besnard
* Julien Jaeger
* Guillaume Mercier

Summary
=======

Organization
------------

The meeting started with the observation that the meeting schedule should be clearer to allow more people to get onboard and participate. Lately, Guillaume had several points to attend to and the schedule has been slightly 
impacted because of this, it was therefore decided that the schedule should be planned sufficiently ahead in time to allow attendees to join in.

We then discussed how the link should be shared and thought of protecting it behind a captcha as done by other WGs. ParaTools is able to host it if needed. Having the meeting link would avoid the complexity of changing the conference medium each time. Such link accompanied by a meeting agenda is to be sent to the mailing list as a reminder (ideally a few days before).

Guillaume then discussed how we should gather inputs from more people, Edgar Leon and `MPI_Bind` was considered as a possibility. Same thing for the hwloc developers. To allow such "guest presentations", a correct schedule is needed. As a consequence, it was decided to put information on the front (Home) page of the wiki. Due to Guillaume's constraints, it is not possible to fix the meeting at a given time-slot (for now) but it appeares that planning ahead in time should compensate for this. Moreover, a meeting every ten days or so should be more convenient than a meeting every week, the goal is to let some time to provide new content.

In short:
- a meeting every ten days
- Guillaume has strong constraints lately preventing a "fixed-date" meeting
- To compensate next meetings will be announced on the wiki ahead of time

Forum follow-up
------------
Guillaume recalled his discussions from the forum, he particularly mentioned that Tony is also considering extensions/modifictions to the of `MPI_Comm_split_type` call -- we should do our best to account for his input 
and possibly interact with the Topology and Collective WG.

He also met Geoffroy Vallée who may give some input on the relation to OpenMP or hybridization in general.
[**Guillaume's comment: there are also people in Bordeaux involved in the OpenMP committee and a meeting is going to
be organized there, so I'll see to participate.**]

More on the technical side, Guillaume fixed in his reference implementation how the "flat" topological levels are folded in response to Forum comments and feedback. As a consequence, the current implementation returns the lowest level instead of the highest level (in a tree where a level contains only one node). The current Git repository reflects these changes and so does the research report on the WG wiki.

The Way Ahead
-------------
As a summary of the working group's subjects of interest three main tracks were identified by Guillaume:

- *Explicit* topological query with for example MPI-T. This track aims at providing a way to describe the actual topology to the end-user.
- *Implicit* topological query with the communicator proposal. In this second proposal, the topology is more abstract (not directly exposed) but it can still be manipulated with compact primitives. It may be simpler and more generalizable than the *explicit* approach.
- *Mapping / Binding* the way *mpirun* arguments differ have to be questioned and the work-group asks the questions of the possibility of a common interface for binding. What is it and how it should be designed with portability in mind?

An email will be prepared on the three "pillars" of the work-group inviting participants to join on the aforementioned subjects. Next conf-calls should start to spread (round-robin?) on these subjects to focus on the technical sides.

The call concluded on the fact that we should start scheduling presentations and producing prototypes as they are the starting point of any discussion. Guillaume has already the split-type code. Jean-Baptiste is working on MPI-T injection and will provide the first version as soon as possible. It should eventually be the same for the "launcher" specification.
