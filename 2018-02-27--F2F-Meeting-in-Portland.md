# Participants
***

* Jean-Baptiste Besnard (remote)
* Nicholas Chaimov
* Sourav Chakraborty 
* Matthew Dosanjh
* Noah Evans
* Nathan Heljm
* Atsushi Hori
* Kavitha Tiptur Madhu
* Guillaume Mercier
* Martin Schulz
* Shinji Sumimoto
* Other people? please add yourselves on this list

Summary
==========

Comm Split Type Presentation
----------------------------
**Guillaume M:**
I presented the hierarchical communicator's proposal, with an emphasis on the 
examples. I will post some pictures on the wiki of these examples so that people
can better understand the functioning, especially with regard to the `MPI_Comm_hsplit_with_roots`
a function that is unclear to most people ( _by the way, a new version of the Research Report 
describing this proposal is now available on the wiki page, with examples better explained and
detailed._)

A sampling of the points discussed:
* The communicator name is not used to convey the topology as a given communicator can reside in multiple levels (NUMA, L3 for example)
* Guillaume noted that an implementation based on MPI_Info (Comm_set/get_info) is ongoing as it is now implemented in OpenMPI.
* In the proposal, each communicator is a strict subset of its parent and as consequence communicators which do not introduce hierarchical effects are ignored.
* The number of levels should be relatively restrained, and there should be no way to compute the number of levels. The call is by construction iterative (the example of irregular topologies was taken).
* The interface was presented as a mean not to add new functions to the standard which is something (the WG) want to avoid

Related Comments
----------------

Here is a list of several comments made during the presentation:

* The same resource with different split-type is possible which is confusing. This leads to the question of communicators matching the hierarchy (bound to a given level).

* Martin: Proposed to retrieve the split color from an MPI-T enumeration before passing it to Comm_Split

* Martin: What about ending with COMM_SELF. Guillaume objected that it depends if you have hardware thread support or not. In all cases, you have to end up as a single process in the end. This is an edge-case where the last level is not COMM_SELF.

* Can the recursive splitting function deadlock? The example showed that it was not the case (thanks to recursive splitting).

* What about creating the whole hierarchy at once without recursively splitting?

* The original *COMM_SPLIT* idea was rejected as it was dimmed unclear particularly with respect to the semantic of the split values (for example MEMORY). See pointers to first tickets in the first telco. This proposal was rejected in Santorini. It is very difficult to add keywords specific to hardware in the standard.

* what happens/how do we handle the case where the process binding changes during the application execution? (e.g an app uses a library that modifies the binding and the app is not aware of it)
   - How does the recursive split library gets notified? (it can happen outside of MPI...)
   - Do you need to recreate the whole hierarchy?
   - See *libquo* from LANL https://github.com/lanl/libquo which manages such contexts in a push-pop manner.

* how do we know the current binding? In fact, the recursive splitting function is a direct consequence of the hardware topology but it does not allow its direct query. This is partly due to the fact that the split proposal does not insert hardware-dependent information (it is high-level).
   - Guillaume mentioned the case of Dist-Graph which in his OpenMPI implementation pins unpinned contexts

* Why do you need the hardware topology, to begin with? You cannot assess your binding with this proposal. MPI Bind could be an alternative to do so. Still, the proposal can give you an idea of the hierarchical levels.

* Maybe use groups instead of communicators, in particular, they have a very rich arithmetic. You could, for example, slice the first element of each communicator to create a "sparse" communicator. Moreover, groups cannot deadlock, unlike
split-type which involves a collective (usually Allather). On this Guillaume proposed an argument to describe how to split the communicator (hint).

* Consistency issue: `MPI_comm_split_type` returns (in our case) the
_highest_ possible level in the hierarchy in case od redundant levels, 
whilst  `MPI_Comm_get_min_hlevel` returns the _lowest_ level.

**Guillaume edit: after checking this point, the current behaviour of `MPI_Comm_split_type` is already to
return the lowest level available in case of redundancy. Thus, if a NumaNode features one Package
that features one L3 cache, all the "Numanode", "Package" and "L3" levels are the same but just one
is returned. It will be "L3" in this case, and not "NumaNode" as I explained in Portland**


* What mechanism is offered to indicate heterogeneous topologies

* Is `MPI_COMM_NULL` a valid return communicator? **my answer: the MPI standard indicates that
if the type value `MPI_UNDEFINED` is used, then `MPI_COMM_NULL` is returned. The standard, however,
does not prevent from returning `MPI_COMM_NULL` in the case of a valid type. Martin thinks that some clarification might be needed for `MPI_Comm_split_type`.** The fact that *Split_type* should always return a valid communicator was discussed.

* The implementation could take the network into account as part of another splitting level (for example with NetLoc)

* Be careful with Info Keys as they may have to start with "mpi_" brought by Jim.

Side Discussions
----------------

Regarding the behavior of `MPI_Comm_split_type` (in the general sense), I've had some 
discussions with Tony Skjellum and he is thinking about changing the prototype of the function.
I will discuss this further with him and see how the changes he envisions for this function 
can/will serve our goals and needs.

I also discussed with Geoffroy Vallée about having interactions with the OpenMP people. Despite
the fact that our proposal is still in its infancy, I think that it is worth having this kind of interactions
in order to propose mechanisms that will also work in the case of hybrid (MPI + threads) applications
and that can be compatible with the mechanisms proposed by other standards/programming models.


Standardizing MPIEXEC
---------------------

Only -np is a recommendation for mpirun. Guillaume shared his concern relative to the lack of uniformization relatively to the pinning management in the various MPI flavors. It is currently not possible to port a given launch script between machine and even between versions of the same MPI. 

Moreover -np is a long option with a single dash! It leads to a lot of complexity in mpirun argument parsing.

We have portables programs but no portable ways to run them. It was mentioned that most "large" centers directly launch with slurm (run -np XX) and bypass mpirun.

After some discussion, it appeared that the standard was relatively open at its beginning not to put pressure on implementors (with diverging implementations) but that it is possible right now to consider a "unified" command with a different name (c.f. Tony)

Such command would face the variability between batch managers. 

Comments on MPI-T "Query"
-------------------------

At the end of his presentation, Guillaume mentioned the alternative MPI-T approach and emitted reserves relative to the complexity of the interface. In particular he argued that to be reasonable it should allow the end-user to get representative data in a flew lines -- otherwise, it won't be used.

ed. This is to be proven false by the MPI-T prototype  Jean-Baptiste


Current Proposals
-----------------

Regarding the proposal, there are three different categories that we should consider:

1. functions to effectively use the topology/hierarchy (I should probably stop to use
the word "hierarchy" as we want to cover also the cases of non-hierarchical topologies).
The hierarchical communicator's proposal falls into this category. The topology is 
_implicitly_ present here and not extensively described but it can be queried.

2. functions and/or means that offer an _explicit _ description of the topology.
It is probably what most people would expect but I think that it is too restrictive.
Once I have a physical topology map, how can I use it in my application? In this regard,
this complements the functions point 1. The MPI_T proposal by Jean-Baptiste falls into this
category.

3. last but not least, I definitely think  that we should offer a set of routines
that would allow the user to explicitly query/change the binding/mapping of the 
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
   - See how the color could be retrieved from MPI-T
- [ ] Implement as a prototype the distance function in the current library (hsplit) => Guillaume 


