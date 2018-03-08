# Participants
***

* Jean-Baptiste Besnard
* Nicholas Chaimov
* Sourav Chakraborty 
* Matthew Dosanjh
* Noah Evans
* Nathan Heljm
* Atshushi Hori
* Kavitha Tiptur Madhu
* Guillaume Mercier
* Martin Schulz
* Shinji Sumimoto
* Other people? please add youselves on this list

Summary
==========

**Guillaume M :**
I presented the hierarchical communicators proposal, with an emphasis on the 
examples. I will post some pictures on the wiki of theses examples so that people
can better understand the functioning, especially with regard to the `MPI_Comm_hsplit_with_roots`
function that is unclear to most peopl ( _by the way, a new version of the Research Report 
describing this proposal in now available on the wiki page, with examples better explained and
detailed._)

Here is a list of several comments I had during the presentation:
* what happens/how do we handle the case where the process binding
changes during the application execution? (e.g an app uses a library
that modifies the binding and the app is not aware of it)
* how do we know the current binding and that is has changed?
* Maybe use groups instead of communicators
* Consistency issue: `MPI_comm_split_type` returns (in our case) the
_highest_ possible level in the hierarchy in case od redundant levels, 
whilst  `MPI_Comm_get_min_hlevel` returns the _lowest_ level.**answer: OK, will do and change
the level returned by `MPI_Comm_split_type` to be the _lowest_ .**
* What mechanism is offered to indicate heterogeneous topologies
* Is `MPI_COMM_NULL` a valid return communicator? **my answer: the MPI standard indicates that
if the type value `MPI_UNDEFINED` is used, then `MPI_COMM_NULL` is returned. The standard, however,
does not prevent from returning `MPI_COMM_NULL` in the case of a valid type. Martin thinks that some
clarification might be needed for `MPI_Comm_split_type`.**

Regarding the beahviour of `MPI_Comm_split_type` (in the general sense), I've had some 
discussions with Tony Skjellum and he is thinking about changing the prototype of the function.
I will discuss this further with him and see how the changes he envisions fir this function 
can/will serve our goals and needs.

I also discussed with Geoffroy Vallée about having interactions with the OpenMP people. Despite
the fact that our proposal is still in its infancy, I think that it is worth having these kind of interactions
in order to propose mechanisms that will also work in the case of hybrid (MPI + threads) applications
and that can be compatible with the mechanisms proposed by other standards/programming models.

Regarding the proposal, there are three different categories that we should consider:
1. functions to effectively use the topology/hierarchy (I should probalby stop to use
the word "hierarchy" as we want to cover alos the cases of non-hierarchical topologies).
The hierarchical communicators proposal falls into this category. The topology is 
_implicitly_ present here and not extensively described but it can be queried.
2. functions and/or means that offer an  _explicit_ description of the topology.
It is probably what most people would expect but I think that it is too restrictive.
Once I have a physical topology map, how can I use it in my application. In this regard,
this complements the functions point 1. The MPI_T proposal by Jean-Baptiste falls into this
category.
3. last but not least, I definitvely think  that we should offer a set of routines
that would allow the user to explicitely query/change the binding/mappping of the 
MPI processes/endpoints of the application. This issue is very important and a proposal
that does not address this would be perceived as incomplete to the Forum.
The work of Edgar Leon with `MPI_Bind` falls into this category.
It is worth noting that during the F2F meeting, we talked about standardizing some
arguments of mpirun/mpiexec.

Current TODOs
-----------------
- [ ] Revive previous tickets linked to the topology
- [ ] See how Sessions URI relate to the split proposal
- [ ] Understand how MPI is subject to the topology (and at which verbosity level)
- [ ] Get input from as many people as possible
- [ ] Prepare tickets on the GitHub to outline our first exploration tracks
- [ ] Implement an MPI-T injection library to experiment with the query model => Jean-Baptiste
- [ ] Implement as a prototype the distance function in the current library (hsplit) => Guillaume 

