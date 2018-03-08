# Meeting Agenda
***
Outlining Exploration Tracks

#  Participants
***
* Julien Adam
* Jean-Baptiste Besnard
* Brice Goglin
* Takahiro Kawashima
* Guillaume Mercier
* Edgar Leon
* Shinji Sumimoto

Summary
==========

Back to the Timing Issue
----------------------------

As per the discussions on the mailing-list due to the hour of this conf-call
we started by discussing the timing of our periodic meetings. Indeed,
thinking of our Japanese participants joining us a 1 AM (local time) we
thought that it was convenient to organize it at the 9 AM (GMT+1) time.
However, as voiced by US participants it was not practical for
them to join in. We, therefore, came with the possibility of arranging three
time-slots in order to be as fair as possible. We, therefore, consider as
discussed on the ML the following candidate slots:

* EU/US (JP at night) -> 5PM GMT+1
* EU/JP (US at night) -> 9AM GMT+1
* JP/US (EU at night) -> 1AM GMT+1

In such conditions, everybody should be able to meet once in a time and the
workgroup can remain as open as possible despite time-zone issues. The question
of who may animate the WG on the US/JP timeslot was raised -- WG is open for
proposals. But as the WG is starting Jean-Baptiste has no problem to join-in to
take notes and bring-in discussion subjects, to begin with. This will be adjusted
according to the future dynamic of the workgroup.

On the Importance of Writing Down in the Wiki
------------------------------------------------------
Guillaume then pursued with a description of his proposal, outlining that
it was written down in condensed form on the GitHub wiki. He insisted
that this was only the initial proposal and that the goal of the WG was
to iterate and discuss it to produce something worth presenting to the Forum.
The final proposal might, therefore, be very different. He then
pointed the WG to the previous ticket links he added inside the first meeting summary.
The WG will have to study them and to gather inputs relatively to the  reason
why they were abandoned.

We then moved to the wiki media by itself and observed that it was a convenient
work area. Indeed, we noted that it was hard to have all the "good ideas" during
a one hour call. Moreover, it is sometimes not easy to clearly express an idea
only through words. All members of the working group are therefore encouraged
to produce written content in order to accompany the discussions. Such
content is on the wiki can be easily shared and cross-edited. 
In addition, this content will prevent us to repeat ourselves if new persons join-in for
example, leaving more time to focus on current questions.

Tickets were also identified as a convenient means of discussing a given
point in a more iterative manner. We agreed that tickets should be created
in the near future to keep track of current exploration axes. The idea
of recording presentations done in the wiki was also raised, they could
be put on youtube and replayed later-on seemed not to be an issue. Brice
who will be able to present Netloc later on to the WG agreed to the principle.



The Search for Use-Cases
------------------------------
Then the discussion shifted towards use-cases. Indeed, the current proposal is
only dealing with collective optimization. Are there other cases where
an actual feedback on topology could be useful? -- probably and we need
to list them and they should shape what we design as a WG.

This was the opportunity to quickly recall our current subject of interest :
Can MPI account for the topology in general, is it of any use and how
could this be done?

Guillaume mentioned that Dan Holmes advocated for a distance metric which
could in a very compact manner address this question. Participants agreed
that this is a very good idea and that it shall be considered in discussions.

Shinji proposed to gather some use-cases relatively to the topological needs
and collect them inside the wiki for later reference. He also outlined that
it would be interesting to be able to query the network topology (fat-tree,
 torus, ... ) from MPI. The WG agreed that such input was of high interest.
Then Guillaume recalled that we should try to get more input like that and
make sure that we cover all "profiles" ranging from MPI developers to end-users.


Around Current Proposal
----------------------------
The call then moved on to a more technical discussion. Jean-Baptiste argued
that a query function could be sufficient to recreate what is now implemented in comm_split 
type. Indeed the only thing you need to do so is to provide a color to the comm split function. 
Such color could be fully exposed through MPI-T without requiring any new function call.

Guillaume then opposed that if we do so we will end up with no standard way of querying 
the topology as it will be at the implementor discretion. On this, the idea of a side-document 
was seen as a possible alternative. But still, it would not be compulsory. Another problem with 
the split-type proposal was the compile-time constants it supposes. Indeed codes may be compiled with
a *SPLIT_SOCKET* value and would fail to compile if you run elsewhere. 
On this, the MPI-T approach has the advantage of allowing conditional branching if the
related *topological key* is not found.

The response of Guillaume was that *hints* could be a way to address the static symbol 
dependency. Indeed, runtimes are free to ignore them. As a consequence, a code using them 
would still be portable (as what is done in MPI-IO, or communicator asserts). 
The WG agreed that this track was appealing, however, a "counter-argument" was found relative 
to the optional nature of the hints. Indeed if you add topological constraints you may want  
to know if they actually did something to assess the quality of your communicator -- is it possible?
(no actual use-cases were provided, however).

We then recalled our current exploration tracks:
* A split-type function with topological additions (including the "keys from runtime" variant)
* An extension of MPI-T providing topological query functions
* A split-type function taking topological hints
* The distance function as introduced by *Dan Holmes* which may cover all
  the other approaches.

Jean-Baptiste proposed to try to develop an MPI-T variable injection prototype
on top of the PMPI interface in order to explore the feasibility of adding
new topology-related variables. It should allow the practical exploration
of the MPI-T approach for a topological query. Guillaume asked to prepare a
description on the wiki relatively to this idea.

Agenda for Portland Meeting
---------------------------------
With the upcoming Portland meeting, Guillaume then presented how he was going
to proceed during the WG time.

He proposed the following points;
* A recap of current discussions during the few first calls
* He will describe the original proposal based on comm_split type
* He will mention the MPI-T track
* He will ask/debate on the question of what should be done by the batch
  manager versus what should be done by MPI -- where is the frontier?
* He will insist on our need for input relatively to *topology use-cases* asking
  all participants to join-in to describe what they lack in MPI topology support.
* Then he will move on to a debate on why previous tickets were not judged
  worth pursuing -- to guide our next exploration tracks.

Closing Word
----------------
Guillaume finished the call by insisting on the fact that he does not see
the workgroup as a way to promote hwloc/netloc-related work. Indeed, his team
has knowledge in the topology issues but the workgroup is larger than that.
The WG has, therefore, to encourage open input to fulfill its goal which is
to provide useful and portable topology primitives inside MPI.

What has to be done for next week
----------------------------------------
* Prepare your ideas for the Portland meeting
* Add content to the wiki and feel free to use it as a work in progress area:
  * Jean-Baptiste: describe the MPI-T injection idea
  * Shinji: Start topology-related use-cases
  * All: please join us
* Create some first tickets on current tracks
* Do the survey to gather as much input as possible (during the F2F)

Current TODOs
-----------------
- [ ] Revive previous tickets linked to the topology
- [ ] See how Sessions URI relate to the split proposal
- [ ] Understand how MPI is subject to the topology (and at which verbosity level)
- [ ] Get input from as many people as possible
- [ ] Prepare tickets on the GitHub to outline our first exploration tracks

New todos:
- [ ] Implement an MPI-T injection library to experiment with the query model
- [ ] Implement as a prototype the distance function in the current library (hsplit)

Done Since the Last Meeting
---------------------------------
- [x] See how we can prepare the Portland F2F meeting
- [x] Have a more detailed presentation of the split proposal (to be completed, though)
