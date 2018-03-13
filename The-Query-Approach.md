#  MPI-T Injection Interface

This document is a work in progress to describe the MPI-T injection interface idea to experiment with the topological query idea.

> ***This page is a work in progress***. No idea here is finalized! If you don't like
> or if maybe you like some of these ideas feel free to join the HW topology
> working group to help develop these ideas.

## Introduction

The hardware-topology working group is willing to expose the underlying topology of a given job inside MPI.
To do so, a portable and descriptive implementation is needed. Such implementation has to face several
constraints that we may list the following:

* Avoid impacting the current MPI interface which already has several functions (and maybe too many)
* Provide a clear and descriptive view of the underlying architecture
* Fulfill the use-cases identified by the work-group
* It should remain portable and should not expose HW/Vendor specific information in the standard

## Motivations

In opposition to the direct approach proposed in the [[Comm Split Type idea|Hierarchical Communicators Proposal]], the MPI-T approach aims at solely providing the information linked to the topology and leaves its usage to the end-user code.
One immediate advantage is that you avoid exposing static constants linked to a given topology level
in your code, unlike what would happen with split types. [_GM comment: there is no such thing imposed in the 
split type approach._] The splitting process is instead dependent
on the existence of a given PVAR that you cant conditionally process. This "optional" support has
to be compared to the possibility of handling these topological functions with hints. However,
when you provide a hint you cannot know whether the information has been used (is is true ??)
whereas if the key is not present you can directly conclude that the feature is not supported.

This now leads us to the drawbacks of MPI-T, in particular in order to provide freedom to implementors
it did not define what are the keys to be supported. A direct consequence is that you may not
be able to enforce the availability of the topology information keys in runtimes -- preventing them
to be eventually widely used. A possible way to circumvent this could be a side-document or
a first convincing (and useful!) implementation which could incite MPI flavors to account for it.

## MPI-T Expressivity

The first point in this argumentations is whether MPI-T can express topological information in
an exhaustive manner. To do so we will have to confront it to the use-cases the work-group will
come up with to check if the MPI-T interface is sufficient to encode the required data.

Some interesting points in MPI-T:
* MPI-T can attach arbitrary data to MPI handles it is then a convenient way to store
attributes such as the topology to allow later query;
* MPI-T is live in current implementations and will not lead to the addition of new MPI
function calls (there are already a lot of function and no feature should be redundant);
* MPI-T can be extended at will as we have no constraints on keys.

The question is then how can we express topology information in this interface. And symmetrically
what do we want to expose in terms of topology. We are in a case where our requirements may
evolve as the use cases appear. As a consequence we can derive the first todo:

- [ ]  Closely follow the use-cases devised by the WG in order to make sure that we can encode all of them in MPI-T.

We are now going to illustrate some potential ideas hoping that new ideas come to enrich this page in a near future.

### Communicator Topology Query

MPI is the common interface to instantiate parallel jobs. It hides several launch steps involving the PMI (in general)
and the processes you get is a consequence of the allocation you have made (number of cores per process, locality,... ).
In this example, we want to ask what is the topology of your communicator.

MPI-T would allow you to attach a *physical topology* key to all communicator objects. Considering that your machine exposes
a network topology such as a torus you may then ask your batch manager to expose slices of this torus which
could be 2D mesh for example. In such configuration, the embedding of the job topology can be fully described.

Dealing with MPI-T this topology can be queried as a simple string. Or do we need to expose internal characteristics
of the graph to make the interface more general (diameter, average connectivity, ... ).

- [ ] How should a topology information be exposed, what is useful?

A consequence is then that the user can now infer the relationship between the rank and the distance.
But is this really true?

### Introduce a n-dimensionnal Rank in MPI

For example, using MPI-T we learn that our COMM_WORLD is a 2D-mesh.
If the mesh is numbered corner to corner with an arbitrary width of 4 using the regular ranks:

```
0  1  2  3
4  5  6  7
8  9  10 11
```
Now consider that we want to compute the distances from rank 5 (using the 1D info):

```
5  4  3  2
1  0  1  2
3  4  5  6
```

We see that obviously, this abstraction failed at describing the underlying network topology.

MPI as per the rank only provides a 1D coordinate which is the MPI comm rank (on COMM_WORLD)
it might be interesting to expose an n-dimensional rank which could account for the topology.
Moreover, such n-d rank could immediately lead to the distance metric idea.

For the 2D mesh this would then be:

```
(0,0) (0,1) (0,2) (0,3)
(1,0) (1,1) (1,2) (1,3)
(2,0) (2,1) (2,2) (2,3)
(3,0) (3,1) (3,2) (3,3)
```

And now if we compute the distance from rank 5 (sorry rank *(1,1)*),
For the sake of simplicity, we use city-block distance:

```
2 1 2 3
1 0 1 2
2 1 2 3
3 2 3 4
```
Here we see that we can now account for topological dependencies between ranks, note that
this definition is tightly bound to the underlying topology and its graph representation.
For example is the city-block distance is valid it could be because of the actual topology
is in 4-neighbor configuration **how to expose this ?**

Here is for example rank *5* actual neighbors:

```
    1
    |
4 - 5 - 6
    |
    9
```

In such case, the Manhattan distance is a *correct* estimator and actually describe the topology. However, this cannot be sufficient for more complex topologies which can be arbitrary graphs. We end up in an embedding problem which is by itself complex. If we want coordinates we have to define the embedding of the arbitrary topology graph inside an n-dimensional mesh.
We are not sure it is easy and this is why our example was a mesh!

- [ ]  Is the n-dimensional rank sufficient to account for all **real** machine topologies can we suppose that all topologies can be embedded in our n-dimensional mesh (considering that we are free to set its dimension). It is tempting to say yes but a graph guru is needed here. [_GM: comment: as it happens, we have one in our group: François Pellegrini, the designer of the ([scotch](http://www.labri.fr/perso/pelegrin/scotch/) graph partitioner._]
- [ ] Is it something realistic?

Getting back to MPI-T and considering the PVAR definition :

```
int MPI_T_pvar_get_info(int pvar_index, char *name, int *name_len,
                        int *verbosity, int *var_class, MPI_Datatype *datatype,
                        MPI_T_enum *enumtype, char *desc, int *desc_len, int *bind,
                        int *readonly, int *continuous, int *atomic)
```

We can expose a value and fully describe it. Moreover, we can add an enum to describe what possible
values are taken e.g.:

- 0 --> "Socket 0"
- 1 --> "Socket 1"

Practically you can attach *labels* to values with this enum.

As we can only provide a single value per MPI-T variable we now have two options to build the n-d rank:

* Use mutiple variables:
    - *rank_0*    --> A value and its enum
    - *rank_1*    --> A value and its enum
    - ...
    - *rank_n*    --> A value and its enum
    - *rank_dim* == n
* Just use a string and let the user parse it:
    - "(0,2,3,4)" --> add an enum describing values
    - It might not be possibles as each dimension could use different labels (for example X and Y)

A "cleaner" option would have been to use data-types but it is forbidden in MPI-T (see 14.3.5).

- [X] How can we expose an n-dimensional rank inside MPI-T?

Looking at the **MPI_T_pvar_handle_alloc** call it returns a *count* value which directly gives the number of *type* elements as described in *MPI_T_pvar_get_info*. An enum can then be used to describe the dimensions.

**Martin** recalled the possilibity of attaching informations to an MPI_Rank object, it is explored further in the [[MPI rank object page|MPI_Rank Object]]

### n-dimensional Rank and Full Topology

Consider that we put hierarchical coordinates on a tree as follows:

```
                   ...0...
               ....       ....
            .....             ....
           0                        1
         ....                    ......
      ...    ...              ...      ...
     0          1            0            1
  ......      .....        .....        ..............
 .      .    .     .      .     .      .      .      .
 0      1    0     1      0     1      0      1      2

```

We end up with what could be seen as a hamming-tree except that we could have other values than 0 and 1 (see later). We can now label each level as follows:

* Machine
* Node
* Socket
* Core

For each of these levels we can then define coordinates as path in the tree:

- Socket 0 for machine 1 --> (0, 1 0)
- Core 0 of socket 1 on machine 1 --> (0, 1, 1, 0)

However, this approach only applies to hierarchical topologies where you "split" the domain in groups.
With this notation, it seems that you can identify which rank belong to the same set as they should
have the first "n-dimensions". Moreover, it could be possible to localize actual MPI ranks in this
tree to account for dedicated resources.

> MPI rank 0 could have coordinates (0,0) and span the resources for (0,0,-,-), for example.

- [ ] Is this hierarchical approach capable of describing every machine?
- [ ] How can it be exposed in MPI-T in an actionable manner?
- [ ] How can it be exposed in MPI-T without leading to storage issues (think of 1.10^6 ranks)?

## MPI-T Injection Prototype

In order to explore the ideas mentioned in this document (and much more), we want to create a light MPI-T injection library. 
To do so we want to wrap the MPI-T interface
to *lie* to the end-user application by intercepting all MPI calls related to MPI-T. This way we will be able
to add new information such as the ones devised in this document.

One point which we will have to be careful of is if we want to attach information to communicators as
we have to capture all the calls related to communicator creation and therefore we cannot limit our
capture interface solely to MPI-T calls.

It would be interesting to provide an extensible library to be used as a vehicle to experiment with
new MPI-T variables possibly for other use-cases.

- [ ]  Write this MPI-T interposition library
- [ ]  Implement the first use-cases
- [ ] See if it leads us somewhere