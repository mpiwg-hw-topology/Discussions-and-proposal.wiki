# MPI Forum Minutes


Discussion about the time slot. Wednesday should be the good day. Guillaume asks whether  we keep all the meetings he proposes to use the EU/US EU/JP calls. He will send an email with the tentative schedule and comments are welcome.

# Program

Start with Rolf’s presentation about topology awareness in MPI_Cart
Bill presentation on his paper at EuroMPI in sync with Rolf’s work
Eventually Geoffrey Vallée is going to discuss MPI + OpenMP binding

# The point on the Three Tracks

- Implicit access :Guillaume postpone the hierarchical communicator discussion it was not ready. He targets the December meeting for reading.
- Explicit access : on the Fujitsu interface
- Topology and pinning : difficult

# Point on Hierarchical Communicator Proposal

Guillaume wrote a text. He also has an implementation as an external library. There are discussions for integration in OpenMPI and MPC. Guillaume has feedback from developers using it in MPMD.


# Rolf’s Presentation

"Topology-Aware Cartesian Grid Mapping with MPI"

## Related content:
https://fs.hlrs.de/projects/par/mpi/EuroMPI2018-Cartesian/

## Slides:
https://fs.hlrs.de/projects/par/mpi/EuroMPI2018-Cartesian/EuroMPI2018_Niethammer+Rabenseifner_ML-Cartesian_slides.pdf

Question, where does the dimension size, comes from? (Guillaume) the answer is that it shall use either hierarchical communicators or a dedicated HW split type. 

Question: Minimizing communications supposes that the slice is a square? (Atsushi) Row major and column major with the need for a pack and unpack which is not optimal. Answer this could be accounted for by weights in the splitting formula.

Question; Is the reorder parameter a no-op? Guillaume thinks that there should be hardware input between implementation so that the behavior is coherent instead of relying on undefined behavior. Answer interface guaranteeing the mapping on a communicator which is sequentially ranked.

Guillaume quickly explained his interface for hsplit. This starts a discussion about the restriction of a smaller communicator when recursively splitting as there are some cases where we may regret preventing this. We can see topology discovery. 

Need for a type splitting on CC-Numa memory to clear out the unknown on type-shared.

# Point By Tony

This is the description of Tony’s idea (by Tony as sent per mail):


int MPI_Comm_isplit_lambda(MPI_Comm comm, MPI_Lambda lambda, void *lambdadata, MPI_Info info, MPI_Comm *newcomm, MPI_Request *request);
When request is complete, then each process has in its return value a new communication newcomm or MPI_COMM_NULL.  The lambda
might look like int lambda(comm, info, lambdadata, color, key);  The results are color, key, and int returns MPI_SUCCESS or an error code.
We have not defined error code behavior yet.   It is expected that the lambda can do non-blocking communication but finishes all communication
before it returns.  Such a lambda is a parallel operation. 

As special cases, the Info could be used to specify that the operation is local or non-communicating,
of we decided this would be a valuable simplification (MPI_LAMBDA_LOCAL, MPI_LAMBDA_PT2PT_ONLY, MPI_LAMBDA_NO_MPI, etc.).  

The lambdadata is formatted to meet the state needs of the lambda operation.    The lambdadata can provide means for a side effect too of arbitrary kinds if
desired by the application.

The blocking operation is similar in concept.  

2) As for adding to the standard isplit_type or split_type, we can define standardize fault tolerance as a simplified example:
MPI_PROCESS_ALIVE (MPI_PROCESS_HAS_FAULTY_NEIGHBORS, MPI_PROCESS_NEEDS_TO_MIGRATE, etc) and the result is that this operation produces a new communicator on the remaining processes in a robust way.
MPI does any consensus it needs as part of this non-blocking operation.  It can also fail if consensus cannot be reached.
That would allow to define one or more standard ways to provide an FT process without mandating all of ULFM's requirements on SHRINK for instance.

This could be elaborated to be N such states related to health of the system.  This is effectively a topology-like operation, but now the topology is based on health,
vs. on nominal performance 

3) From the perspective of a content-addressable type approach, we could combine a lambda-type with an assertion.  For instance, if there is an event-driven
mechanism added to MPI (or through tools chapter), we could have types that say that zero-width, non-persisting events have occurred.  

Another thought: For a given split type, we could allow libraries and applications to define such types, like "process alive" and then register callbacks (the predicate or lambda).
This alternative separates in space and time from the invocation the specific function used.  It is not more or less powerful, maybe less easy to use.  
Defining types in this way would be communicator-wide.

Anyway, this is early and rough, but having functions execute rather than just defining types can be extremely useful.   The complexity of those functions must be defined;
the ability to assure that new MPI functionality added for MPI-4 and beyond is really atomic, rather than stove piped, could be an outcome of supporting a feature set like this.
The ability to add types at runtime, as well as support implementation-specific types, offers to help support multiple modes of fault tolerance, for instance, withotu mandating
a full fault-tolerance subsystem; it could be as simple as just one TYPE as mentioned above.  MPI would, in such a case, have to do all the clean up associated with a dead
process.  

This is a strawman.  Please critique.


# Guillaume HSPLIT Presentation

 Presentation of the « new » interface and comments around the text. 

Discussion on adherence with respect to MPI using the query function as it ends up being implementation dependent. How can a program be portable in such condition? The example is that I need to run a program inside L2 cache.

What about guidelines with respect to naming levels ??

A big weakness is that the topology cannot be mapped as a tree.

# Discussions around Pinning

Geoffroy discussed his vision of pinning and told that it is not part of MPI for him but more of PMIx. In addition, Guillaume discussed the issue with varying MPI parameters. He has contacts in the OpenMP group to discuss potential collaborations/examples. Dan added that the P2P group considered memory management (in response to the fact that OMP is more focused on memory management).

