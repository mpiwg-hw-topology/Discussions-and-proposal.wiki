### Open MPI
As in version 4.0.1, Open MPI defines its own `split_type` values for the 
`MPI_Comm_split_type` function. Current custom values are:
* `OMPI_COMM_TYPE_CLUSTER`
* `OMPI_COMM_TYPE_CU`
* `OMPI_COMM_TYPE_HOST`
* `OMPI_COMM_TYPE_BOARD`
* `OMPI_COMM_TYPE_NODE` (alias to `MPI_COMM_TYPE_SHARED`)
* `OMPI_COMM_TYPE_NUMA` 
* `OMPI_COMM_TYPE_SOCKET`
* `OMPI_COMM_TYPE_L3CACHE`
* `OMPI_COMM_TYPE_L2CACHE`
* `OMPI_COMM_TYPE_L1CACHE`
* `OMPI_COMM_TYPE_CORE`
* `OMPI_COMM_TYPE_HWTHREAD`

Only **intranode** types are therefore defined.

These **hwloc-based** types have been added in 2014 and this work has not been updated since.

Please note also that `OMPI_COMM_TYPE_NODE` is an alias to `MPI_COMM_TYPE_SHARED`. This is not 
correct, as nodes (whatever that means) can be interconnected by a technology that allows 
the sharing of address space portions between processes (e.g Scalable Coherent Interface/NUMALink/NUMAConnect).

Source :  in [Open MPI](https://www.open-mpi.org/software/ompi/v4.0/), see file openmpi-4.0.1/ompi/mpi/c/comm_split_type.c

### MPICH
As in version 3.3, MPICH defines a single `split_type` value to perform a hardware-topology
base split : `MPIX_COMM_TYPE_NEIGHBORHOOD`. The split is then guided with the use of two **info keyvals**:
* `SHMEM_INFO_KEY` (intranode case)
* `NETWORK_INFO_KEY` (internode case)

1. For **intranode** splitting, MPICH relies on strings derived from **hwloc types**:

```
static struct shmem_processor_info_table shmem_processor_info[] = {
    {"machine", HWLOC_OBJ_MACHINE},
    {"socket", HWLOC_OBJ_PACKAGE},
    {"package", HWLOC_OBJ_PACKAGE},
    {"numa", HWLOC_OBJ_NUMANODE},
    {"core", HWLOC_OBJ_CORE},
    {"hwthread", HWLOC_OBJ_PU},
    {"pu", HWLOC_OBJ_PU},
    {"l1dcache", HWLOC_OBJ_L1CACHE},
    {"l1ucache", HWLOC_OBJ_L1CACHE},
    {"l1icache", HWLOC_OBJ_L1ICACHE},
    {"l1cache", HWLOC_OBJ_L1CACHE},
    {"l2dcache", HWLOC_OBJ_L2CACHE},
    {"l2ucache", HWLOC_OBJ_L2CACHE},
    {"l2icache", HWLOC_OBJ_L2ICACHE},
    {"l2cache", HWLOC_OBJ_L2CACHE},
    {"l3dcache", HWLOC_OBJ_L3CACHE},
    {"l3ucache", HWLOC_OBJ_L3CACHE},
    {"l3icache", HWLOC_OBJ_L3ICACHE},
    {"l3cache", HWLOC_OBJ_L3CACHE},
    {"l4dcache", HWLOC_OBJ_L4CACHE},
    {"l4ucache", HWLOC_OBJ_L4CACHE},
    {"l4cache", HWLOC_OBJ_L4CACHE},
    {"l5dcache", HWLOC_OBJ_L5CACHE},
    {"l5ucache", HWLOC_OBJ_L5CACHE},
    {"l5cache", HWLOC_OBJ_L5CACHE},
    {NULL, HWLOC_OBJ_TYPE_MAX}
};
```
2- For **internode** splitting, MPICH relies on both **hwloc**- and **non-hwloc**-derived strings:
* `hfi`
* `ib`
* `eth`
* `en`

Network switch levels are managed through **netloc**, the **hwloc** extension to deal with networks

It is also possible to split a given dimension in the case of a Torus topology.

3- GPUs are also supported thanks to **hwloc**:
* `gpu`

Note that there is no alias to `MPI_COMM_TYPE_SHARED`.

Source : in [MPICH](https://www.mpich.org/downloads/), see file  mpich-3.3/src/mpi/comm/comm_split_type.c

### Hsplit
Hsplit currently defines a single `split_type` value: `MPI_COMM_TYPE_HW_DOMAIN`.
The split operation can also be guided by an **info keyval**: `MPI_HW_DOMAIN_TYPE`
* if no value (string) is provided, then the splitting operation is recursive and
based on information provided internally by **hwloc**, as described in this [document](https://github.com/mpiwg-hw-topology/hw-topology-issues/blob/master/hsplit_interface.pdf) (page 3).
* if a value is provided, it is used to guide the split operation. 

1- For **intranode** splitting, **hwloc-derived** strings are used.
Since `hwloc_type_sscanf` will match a lot a possible values, no definite list 
of values (strings) are currently defined in Hsplit.

2- For **internode** splitting, **netloc** is used to manage network switches.
The following strings are usable:
* `Net_level[0-9]` 
* `Net_Level[0-9]`
* `Netlevel[0-9]`

E.g:  `Net_Level0`, `Net_Level1`, etc.  

There is no alias to `MPI_COMM_TYPE_SHARED`.

Source :  [Hsplit](http://mpi-topology.gforge.inria.fr/). 
