Meeting Agenda
================
Fujitsu MPI-aware extensions to interact with K Computer network architecture.

Participants
============
* Guillaume Mercier (Bordeaux-INP/Inria)
* Jean-Baptiste BESNARD (ParaTools)
* Shinji Sumimoto (Fujitsu)
* Edgar Leon (LLNL)
* Julien Adam (ParaTools)
* Kavitha Madhu (ANL)

Summary
========
We went through the set of [slides](https://github.com/mpiwg-hw-topology/hw-topology-issues/blob/master/MPI-HW-Topo-WG-fujitsu-extention.pdf) provided by Shinji. This topology is based on a 6-D Mesh/Torus, a job allocating a « slice » of it. From this architecture, Shinji explained why user applications showed a real need for a query model. 
He then introduced the Fujitsu MPI extensions (the list of functions is given below) allowing applications to request the network « slice » and create a relationship between MPI ranks and their position on the mesh : 

* `FJMPI_Topology_get_dimension`
* `FJMPI_Topology_get_shape`
* `FJMPI_Topology_rank2*` (« * » stands for coordinates in 1D, 2D or 3D)
* `FJMPI_Topology_*2rank`
* `FJMPI_Topology_cart_reorder`
* `FJMPI_Topology_sys_rank2xyzabc`
* `FJMPI_Topology_sys_xyzabc2rank`
* `FJMPI_Topology_rel_rank2xyzabc`
* `FJMPI_Topology_rel_xyzabc2rank`

Guillaume noticed the great number of functions and suggested it would be easier to focus on a subset of them to first enrich the MPI interface with topology-aware functions. There was an agreement that the extension from Fujitsu should be pushed as a ticket in front of the Forum to get feedback on the « direct » approach, with the possibility of falling back to MPI-T if the method if judged too intrusive.

In a second part, Guillaume presented his new interface aka the distance function that he implemented as part of the hierarchical communicators' interface: 
```
int MPIX_Get_hwtopo_neighbours(MPI_Comm comm, int hops, int metric,int *size,int **proc_array);

```
Actually, the first argument (`comm`) should not be needed for this but returning an array of rank without
a context in which they have a meaning is impossible. As a consequence, introducing an `MPI_Rank` object, as already
evoked by Jean-Baptiste in the MPI-T approach is an interesting possibility. The idea is to decouple the notion of a process (or Virtual Processing Entity, VPE) from the rank to access it. Mapping processes is then a matter of
matching VPEs to PPEs (Physical Processing Entities). Question: what are VPEs? They could be MPI Processes (which are not clearly defined), endpoints, threads... Does this overlaps what is done/proposed in Sessions?



