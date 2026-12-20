# P4L3: Distributed Shared Memory

## 1. Preview

This lecture discusses **distributed shared memory (DSM)** systems as an example of applications that perform **distributed state management**. Although much of the discussion will be in the context of memory management, the methods discussed are applicable to other types of distributed applications as well.

In particular, the lecture will examine several design alternatives for DSM systems and the trade-offs associated with these design decisions. Additionally, the lecture will discuss several **consistency models** commonly used in systems that manage distributed, shared state.

## 2. Visual Metaphor

<center>
<img src="./assets/P04L03-001.png" width="650">
</center>

Recall in the previous lecture on memory management (cf. P3L5), a visual analogy was made between the memory contents of a process and the parts used by workers sharing a single work space. Building off of this analogy, managing **distributed shared memory** is like managing tools/parts across *all* workspaces in a toy shop.

As indicated in the figure shown above, there are multiple distributed nodes (e.g., parts distribution centers) working together towards providing a service. The service provided is the sharing of tools and toy parts among workers that are working at multiple such workspaces (i.e., any given location may have multiple such workspaces within it).

| Characteristic | Distributed Toy Shop Workspaces | Distributed Shared Memory |
| :--: | :--: | :--: |
| Must decide placement | Place resources closest to relevant workers | Place memory (pages) close (i.e., in physical memory) to relevant processes (i.e., those which created the content and/or use the content) |
| Must decide migration | Move resources to relevant workers as soon as possible | When a process requires access to memory that is stored in a page frame on a remote node, provide a policy for how to migrate/copy memory (pages) content from the remote node to the local node (i.e., local physical memory) |
| Must decide sharing rules | How long can resources be kept? When are they ready? How to store? etc. | Since a memory page can be accessed *concurrently* by multiple processes, and additionally there may be multiple copies of the memory page among different locations in the system, it is important to establish rules to ensure that the memory operations are properly ordered (i.e., how they are propagated across the different copies) to ensure a consistent view of the entire memory |

## 3. Reviewing DFSs

<center>
<img src="./assets/P04L03-002.png" width="650">
</center>

Recall from the previous lecture that a **distributed file system (DFS)** is an example of a distributed service in which the state (i.e., the files) is stored on some set of nodes (i.e., the file servers). The file servers are in turn accessed by a number of distributed nodes (i.e., the clients). The file access operations on these files (e.g., `open`, `read`, `write`, etc.) constitute the service provided by the servers and requested by the client nodes.

The primary focus of the preceding lecture was on the mechanisms for **caching** the data maintained by the servers on the client machines. Recall the utility of caching in this context.
  * **Performance** - From the perspective of the clients, the files can now be accessed more quickly.
  * **Scalability** - Since some operations are now performed by the clients, the servers need no longer perform every single access. Consequently, the servers (and hence the distributed file system as a whole) can scale to support a larger number of clients and potentially serve a larger number of files.

However, what happens when there are *multiple file servers*? How do these servers control and coordinate access to the shared state (i.e., the shared files) among themselves?

Furthermore, consider a situation in which all of the nodes in the system are both servers, storing files and providing access to these files, and clients, issuing requests to other nodes. In this case, there is no clear distinction between client and server nodes, since every node performs all of these services.

It is these latter types of distributed applications that will be discussed in this lecture on distributed shared memory. In particular, all of the nodes in the distributed environment both maintain state and provide access to that state (i.e., perform the server functionality), as well as issue requests to other nodes in the system, their *peers* (i.e., perform some of the client functionality discussed previously).

## 4. Peer Distributed Applications

<center>
<img src="./assets/P04L03-003.png" width="650">
</center>

As an example of an application in which there is no clear distinction between servers and clients, consider **big data** applications. The state of such an application is distributed and stored across all of the nodes. The processors on these nodes execute applications (e.g., analytics codes, data mining codes searching for patterns, searches to answer a Google web search request, etc.) that access the state distributed across the other nodes in the system.

A key characteristic of these applications is that every node in the system "**owns**" some portion of the state. Here, ownership refers to state stored locally on a particular node or generated by a computation executing on that node. The overall state of the application is the union of these individual portions of the state.

In this sense, all of the nodes are **peers**. Each requires access to state located anywhere in the system, and each provides the other nodes in the system with access to its locally stored state.

For instance, consider a large web search application such as Google. The state of the application (i.e., information regarding every web page in the world) is stored on many machines and is also processed on all of these machines. Each time a web search is issued, it may be processed on a different processor in the distributed system. Regardless of which processor receives the request, the state needed to perform the search may reside on some of the other nodes.

Similarly, applications such as Facebook and YouTube maintain state that includes billions of images and videos. Some computation is performed on this distributed content (e.g., detecting particular objects in images and videos, transforming them into different formats and sizes, etc.). The code performing these operations (e.g., transcoding videos) may execute on different nodes in the system and may need to access state distributed across other nodes.

Thus, each node is responsible for managing and providing access to its locally stored state, while at the same time accessing state stored by the remaining nodes in the system.

***N.B.*** The term "peer" is used here with some qualification. In these applications, there may still be designated nodes responsible for the overall management and configuration of the system. In particular, some of the control plane or management plane tasks may be performed by a more centralized set of designated nodes. In a **peer-to-peer** system, even the overall control and management of the system would be performed by all of the nodes.

## 5. Distributed Shared Memory (DSM)

<center>
<img src="./assets/P04L03-004.png" width="650">
</center>

A concrete example of this type of application is **distributed shared memory (DSM)**. Distributed shared memory is a service that manages memory across multiple nodes in such a manner that the applications executing on top of it have the illusion of executing on a shared memory machine (e.g., an SMP).

Each node in the system owns some portion of the physical memory (i.e., some state) and provides the operations on that state (i.e., reads and writes), which may originate from any of the other nodes in the system.

Additionally, each node must participate in some **consistency protocol** to ensure that shared accesses to the state have meaningful semantics. For instance, when nodes read and write shared memory locations, these reads and writes must be ordered and observed by the remaining nodes in some meaningful manner. Ideally, they would be observed in exactly the same manner as if this were indeed a shared memory machine.

Using distributed shared memory as an example, this lecture will illustrate some of the issues that arise in distributed state management, beyond the issues of caching discussed in the preceding lecture on distributed file systems. Additionally, the lecture will examine consistency protocols useful in these situations.

<center>
<img src="./assets/P04L03-005.png" width="650">
</center>

Why is it important to study distributed shared memory mechanisms? In particular, these mechanisms permit **scaling** beyond the limitations on how much memory can be incorporated into a single machine.

Consider a multithreaded application, or more generally any application developed with the expectation that there is shared memory on the underlying platform. If it subsequently becomes necessary to support workloads requiring more state, more memory must be added to the system.

However, in considering the cost of a computer system as a function of the amount of memory with which it is configured, beyond a certain point the cost begins to increase quite rapidly. Machines with very large amounts of memory can cost on the order of half a million dollars. With distributed shared memory, additional nodes can simply be added, thereby providing shared memory at a considerably lower cost.

Clearly, accessing remote memory is slower than accessing local memory. However, by judiciously determining where to place the data initially, how to migrate the data among nodes, and what sharing semantics to enforce upon an update, it may be possible to hide these differences in access times from the applications. In fact, the applications may not perceive any slowdown as a result of executing in a distributed environment. One objective of this lecture is to identify some of the opportunities for hiding these differences.

Distributed shared memory is becoming increasingly relevant given the low latencies achievable among nodes using commodity interconnect technologies. For instance, the interconnects used to connect servers in a datacenter provide **RDMA (remote direct memory access)** interfaces, permitting very low-latency accesses to remote memories. The improvement in remote access times afforded by these interconnects makes DSM-based solutions increasingly viable.

## 6. Hardware vs. Software DSM

<center>
<img src="./assets/P04L03-006.png" width="650">
</center>

Distributed shared memory can be supported either in **hardware** or in **software**.

A key component of hardware-supported DSM is a high-end interconnect. The operating system executing on each individual node is under the impression that it has a much larger physical memory, comprising the memory of multiple physical nodes in the system. Accordingly, the operating system can establish virtual-to-physical memory mappings corresponding to memory locations on *other* nodes.

Accesses to memory locations that do not correspond to local physical memory are passed to the network interface card (NIC) for this high-end interconnect. The NIC knows how to translate the memory operation into an actual message to be sent to the appropriate remote node (i.e., to the appropriate NIC).

The NICs on these nodes participate in the various aspects of servicing memory accesses and managing memory consistency. Additionally, they support certain atomic operations, similar to the atomics discussed previously in the context of shared memory systems.

Although it is convenient to rely on the hardware to perform all of these operations, this type of hardware is typically very expensive, and is used only in very high-end machines or supercomputing platforms.

Alternatively, distributed shared memory can be implemented in **software**. In this case, the software must:
  * Determine which memory accesses are local vs. remote and, whenever necessary, create and send the corresponding messages to the appropriate nodes.
  * Accept messages from other nodes and perform the requested memory operations on their behalf.
  * Participate in all aspects of supporting memory sharing and consistency.

This functionality can be implemented at the level of the operating system, or with the support of a programming language and the run-time for that language.

## 7. Implementing DSM Quiz and Answers

According to the paper *Distributed Shared Memory: Concepts and Systems*" by Protic et al. (1996), what is a **common task** that is implemented in software in **hybrid** (hardware and software) distributed shared memory (DSM) implementations? (Select the correct option.)
  * prefetch pages
    * `CORRECT` - Prefetching is a software-implemented task/feature, whose usefulness depends on whether a particular application's access pattern benefits from this.
  * address translation
  * triggering invalidations

***N.B.*** Address translation and triggering invalidations are well-defined operations which are easier to implement using hardware support than using software.

***Instructor's Note***: cf. p. 76 of the reference paper, section "*Hybrid DSM Implementations*."

## 8-10. DSM Design

### **8. Sharing Granularity**

<center>
<img src="./assets/P04L03-007.png" width="650">
</center>

One of the first considerations in designing a distributed shared memory system is the **granularity of sharing**.

In SMP systems, the granularity of sharing is a **cache line**. The hardware tracks concurrent memory accesses at the granularity of an individual cache line. Upon detecting a modification to a cache line shared with other caches, it triggers the necessary coherence operations (e.g., invalidations).

Consider the cost in a distributed system of sending a message over the network to other nodes for every cache-line-sized write. The resulting performance degradation could be sufficiently large as to make it difficult to justify using such a system. Consequently, DSM designs consider other granularities of sharing, including individual variables, pages of virtual memory, and entire objects as defined by a higher-level programming language.

**Variables** are meaningful from the perspective of the programmer. Consequently, a DSM system could potentially benefit from explicit information provided by the programmer regarding how and when individual variables should be shared. However, this is still potentially too fine a granularity. Many variables (e.g., integers) occupy only a few bytes, in which case the overheads of the DSM system would still be quite high.

It makes more sense to consider a larger unit of sharing, such as an entire **page** of data or a larger **object**. If the DSM system is to be integrated at the operating system level, the operating system has no notion of objects. It understands pages of virtual memory, which it attempts to map to underlying physical page frames.

Consequently, at the operating system level, it makes sense to implement a **page-based DSM**. The operating system would track modifications to pages and, upon a page modification, trigger the necessary exchange of messages with remote nodes. Given the larger size of pages (recall that a common page size is `4 KB`), it is possible to amortize the cost of the remote access over this larger granularity.

With some assistance from the compiler, application-level objects can be laid out on different pages, in which case it is possible to rely entirely on the page-based mechanism provided by the operating system.

Alternatively, the programming language and its run-time can support DSM directly. In this case, the run-time understands which objects are local and which are remote. For remote objects, the run-time generates the necessary communications with remote nodes and performs the operations required to provide distributed shared memory.

The benefit of this approach is that the operating system need have no knowledge of the DSM implementation, and therefore need not be modified. However, this is a less general solution, applicable only to those languages for which such DSM support is available.

<center>
<img src="./assets/P04L03-008.png" width="650">
</center>

As the granularity of sharing increases, an important problem to be aware of is **false sharing**.

Consider a page (or even a higher-level object) containing two variables, `x` and `y`, as in the figure shown above. A process `P1` on one node exclusively accesses and modifies `x`, with no interest whatsoever in the contents of `y`. Similarly, a process `P2` on another node is concerned exclusively with `y`, and makes no reference to `x`.

However, `x` and `y` reside on the *same page*. At this granularity of sharing, all that the DSM system recognizes is a shared page. Consequently, it interprets the two writes to this page as concurrent accesses to the same location and triggers the necessary coherence operations (e.g., invalidations, updates, etc.) to maintain consistency between the two copies.

Observe that neither process benefits from the overhead of performing these operations. `P1` is unconcerned with what happened to `y`, and `P2` is similarly unconcerned with what happened to `x`.

To avoid such situations, the programmer must take care in allocating and laying out data on pages, or in grouping data into higher-level objects. Alternatively, a sufficiently sophisticated compiler may be able to distinguish what is actually shared state, to be allocated together within a page or object, from data whose placement together would give rise to false sharing.

### **9. Access Algorithm**

<center>
<img src="./assets/P04L03-009.png" width="650">
</center>

Another important consideration in designing a DSM system is the type of **access algorithm** to be supported, i.e., the types of applications that will execute on top of the DSM layer.

The simplest example is that of a **single reader/single writer (SRSW)**. For such applications, the principal role of the DSM layer is to provide additional memory by permitting the application to access remote memory. In this case, there are no particular consistency- or sharing-related challenges to be addressed by the DSM layer.

More complex examples include applications with **multiple readers/single writer (MRSW)** or **multiple readers/multiple writers (MRMW)**. In these cases, in addition to determining how to read or write the correct physical memory location in the distributed system, it is necessary to ensure that:
  * Reads return the correct (i.e., most recently written) value of a particular memory location.
  * All of the writes performed are correctly ordered.

This is necessary in order to present a consistent view of the distributed state (i.e., the distributed shared memory) to all of the nodes in the system.

Since the multiple-reader/single-writer case is a simpler, special case of the multiple-reader/multiple-writer problem, the discussion in this lecture will focus on DSM support for multiple readers and multiple writers.

### **10. Migration vs. Replication**

<center>
<img src="./assets/P04L03-010.png" width="650">
</center>

For a distributed shared memory solution to be useful, it must provide good performance to the applications. Given that the principal service provided by a DSM system is access to memory locations, the relevant performance metric is the **latency** with which processes executing on any of the nodes can perform remote memory accesses.

Clearly, accessing local memory is faster than accessing remote memory. How, then, can the number of instances in which memory is accessed locally be maximized?

<center>
<img src="./assets/P04L03-011.png" width="650">
</center>

One technique for maximizing the number of local accesses, thereby achieving low latency, is **migration**. Whenever a process on another node needs to access remote state (e.g., the state on node `1` in the figure above), the state is copied over to that other node.

<center>
<img src="./assets/P04L03-012.png" width="650">
</center>

This makes sense in the single-reader/single-writer case. Since only one node at a time will be accessing the state, it makes sense to move the state to the node on which that single entity resides.

However, moving the data (i.e., copying it to the remote node) incurs some overhead. Consequently, even in the single-reader/single-writer case, care must be taken in determining when to trigger migration. For instance, if only a single access is to be performed at the new location, the cost of copying the entire state over to node `4` will not be amortized. There is little to be gained in terms of reduced access latency if all of this data must be copied for the sake of a single read or write.

<center>
<img src="./assets/P04L03-013.png" width="650">
</center>

In the more general case of multiple readers and multiple writers, continually migrating the state from one node to another makes little sense, since multiple nodes need to access the state at the same time.

A more general mechanism is **replication**, whereby the state is copied onto multiple nodes, potentially all of the nodes in the system. The use of **caching**, whereby a copy of the state is created on each node on which it is accessed, can result in behavior similar to that achieved via replication.

The difficulty with this approach is that it requires **consistency management**. The state can now be accessed concurrently on multiple nodes. Consequently, it is necessary to coordinate these operations so as to order all of the writes and propagate the most recent write to whichever node performs the next read.

<center>
<img src="./assets/P04L03-014.png" width="650">
</center>

One means of controlling the overhead associated with consistency management is to limit the number of replicas (i.e., the number of copies of the state that can exist in the system at any given time). Observe that in the figure shown above, only nodes `1`, `3`, and `4` have copies of the state. The overhead of consistency management is proportional to the number of copies that must be kept consistent.

## 11. DSM Performance Quiz and Answers

If **access latency** as a performance metric is a primary concern, which of the following **techniques** would be best to use in a distributed shared memory (DSM) design? (Select all that apply.)
  * migration
    * `DOES NOT APPLY` - This is suitable for a single-reader, single writer (SRSW) system, however, not in other configurations (e.g., multiple readers and/or multiple writers).
  * caching
    * `APPLIES` - Bringing the data onto the node where it is accessed improves(i.e., reduces) the latency of the subsequent access operations on that data. 
  * replication
    * `APPLIES` - In general, creating copies of the data that are potentially closer to where the data can also improve (i.e., reduce) the latency of access operations on the data.

***N.B.*** For many concurrent write operations, caching and replication can also result in high overheads.
  * Recall the Sprite file system (cf. P4L2), which disables caching in the presence of multiple concurrent writers in order to avoid dealing with multiple invalidations and/or loss of consistency.

## 12. DSM Design: Consistency Management

<center>
<img src="./assets/P04L03-015.png" width="650">
</center>

Once multiple copies of the same data (e.g., a page or object) are permitted to reside in multiple locations, the question arises of how to maintain **consistency** among these copies.

Since DSM is intended to behave similarly to shared memory in shared memory multiprocessors, recall from the lecture on synchronization (cf. P3L4) the two mechanisms for consistency management in such multiprocessors, namely **write-invalidate** and **write-update**.

With write-invalidate, when the contents of a memory location cached in multiple caches are modified by one CPU in its cache, this fact is propagated to the other caches via the coherence mechanism. The other caches then *invalidate* their cached contents.

<center>
<img src="./assets/P04L03-016.png" width="650">
</center>

Alternatively, with a write-update coherence mechanism, the other caches receive the newly *updated* contents of the particular memory location.

<center>
<img src="./assets/P04L03-017.png" width="650">
</center>

In a shared memory multiprocessor, the requisite coherence operations are triggered by the hardware support for shared memory on *every single write*. Given the latencies and costs associated with communication in a distributed system, the overhead of doing this in a DSM system would be prohibitively high.

<center>
<img src="./assets/P04L03-018.png" width="650">
</center>

Consequently, for distributed shared memory, consider coherence operations more closely resembling those discussed in the lecture on distributed file systems.

One possibility is to **push** invalidation messages when a data item is written to. This is similar to the server-based approach discussed in the context of distributed file systems. Recall, however, that in DSM systems, state management is performed by all of the peers, i.e., there are no clients and servers per se.

Alternatively, nodes can **pull** information regarding modified state from one or more of the other nodes in the system. This can be done periodically or purely on demand (e.g., whenever a process needs to access the state locally, it checks with the other nodes to determine whether the state has been modified).

The terms *push* and *pull* are commonly used to distinguish between a more **proactive** and a more **reactive** approach to accomplishing a task (in this case, maintaining consistency between nodes in a distributed system). There are several other terms associated with these two approaches.
  * **Eager vs. lazy** - The push-based method is *eager*, inasmuch as it forces the immediate propagation of information. The pull-based method is *lazy*, obtaining the information when it is convenient or when it becomes absolutely necessary.
  * **Pessimistic vs. optimistic** - The eager, push-based method is *pessimistic*, in that it assumes the worst, i.e., that the modified state will be needed immediately at other nodes. Consequently, the nodes are in a hurry to notify others that a modification has occurred. The *optimistic* approach assumes that the modified state will not be needed elsewhere anytime soon, and that there will be ample opportunity to accumulate information regarding modifications before incurring the cost of sending an invalidation or moving data across the system.

For either approach, precisely when these operations are triggered (e.g., after each modification, at intervals of `5 seconds`, `10 seconds`, `1 millisecond`, etc.) depends on the **consistency model** for the shared state, discussed later in this lecture.

## 13. DSM Architecture

<center>
<img src="./assets/P04L03-019.png" width="650">
</center>

Given the preceding discussion, consider how a **page-based, operating-system-supported DSM** can be designed. The system consists of a number of nodes, each with its own physical memory. Each node can contribute either a portion or the entirety of its physical memory to the DSM system.

Suppose, as in the figure shown above, that only a portion of each node's physical memory is contributed to the DSM service and can be explicitly addressed as such. The remainder of the memory is used for caches, replication, or metadata needed by the DSM layer.

The pool of memory regions (i.e., pages) contributed by the individual nodes constitutes the **global shared memory** available to applications executing in the system. Each page in this pool can be uniquely identified based on the identifier of the node on which it resides and the page frame number of the particular physical memory location. The node on which a page resides is typically referred to as the **home node** of that page.

<center>
<img src="./assets/P04L03-020.png" width="650">
</center>

Suppose that the DSM system is to support the most general case, i.e., applications requiring multiple readers and multiple writers. In order to deliver acceptable performance (in particular, low memory access latency), the DSM layer incorporates **caching**. Pages are cached on the nodes on which they are accessed.

For pages cached at remote nodes, the home node (or **manager node**) is responsible for driving the coherence-related operations. Accordingly, it maintains the state necessary to keep track of the readers, writers, whether a cached copy has been modified, etc. In this manner, all of the nodes in the system are responsible for some portion of the management of the distributed memory.

Observe that the information maintained at the home node is similar to the information maintained by the servers in the distributed file system example. In this case, however, *each* node acts both as a server for a particular portion of the shared memory and as a client with respect to the other nodes. Consequently, whenever a node caches some portion of memory residing at a remote site, it participates in interactions with the corresponding home node.

<center>
<img src="./assets/P04L03-021.png" width="650">
</center>

In particular, the home node must keep track of which pages are accessed, by whom, and whether they have been modified. It may also be desirable to incorporate mechanisms for dynamically enabling/disabling caching (for reasons similar to those discussed in the context of the Sprite file system). Another useful piece of information is which pages are locked. All of this information is used in enforcing the sharing semantics supported by the DSM system.

Suppose that a particular page is accessed repeatedly, perhaps even exclusively, on a node other than its home node. It would be expensive to repeatedly contact the home node to perform the requisite state updates. Consequently, it is useful to distinguish between the **home node** and the **owner** of a page.

The owner is the node that currently owns the page (e.g., the exclusive writer). This node can control the state updates and drive the consistency-related operations. The owner may therefore differ from the home node. In fact, ownership may change as the entity accessing the page migrates through the system, or as new processes or threads requiring access to the page become owners themselves.

In this case, the role of the home node for the page (node `2` in the example shown above) is to keep track of the *current owner* of that page.

<center>
<img src="./assets/P04L03-022.png" width="650">
</center>

In addition to creating copies of pages on demand via caching, **replicas** of pages can be explicitly created for purposes of load balancing, avoiding hot spots, or improving reliability (i.e., ensuring that the contents of a page are not lost upon failure of a node).

For instance, in a datacenter environment in which distributed shared state is managed across a large number of machines, it may make sense to maintain three copies of the shared state:
  * On the original machine
  * On a nearby machine (e.g., in the same rack)
  * On a more remote machine (e.g., in another rack or potentially even in another datacenter)

Consistency among these replicas is controlled by either the home node or a designated management node.

## 14. Summarizing DSM Architecture

<center>
<img src="./assets/P04L03-023.png" width="650">
</center>

In summary, the following are some of the key architectural features of a **page-based distributed shared memory system**.
  * Each node contributes a portion of the pages in its main memory to the DSM layer.
  * Local caches are maintained to improve performance by minimizing the latency of accessing state stored on remote nodes.
  * All nodes are responsible for some portion of the distributed memory and its management. In particular, the home node for a page manages accesses to that page and tracks which node currently has ownership rights to the page.
  * Explicit replication may additionally be used to facilitate load balancing, further improve performance, and address reliability concerns.

## 15. Indexing Distributed State

<center>
<img src="./assets/P04L03-024.png" width="650">
</center>

An important consideration in a distributed shared memory system is how to determine **where a particular page is located**. To this end, the DSM component must maintain some metadata.

Consider first how a page is identified. Recall that the address of a page can be specified in terms of a node identifier and a page frame number local to that node. Furthermore, the node identifier identifies the *home node* for the page.

Observe that, given this address format, the address itself directly identifies the manager (i.e., the home node) that maintains the information regarding the page. Simply by examining the address of a page, *any* node in the system can uniquely determine the manager for that page.

In effect, the information regarding how to locate the manager of a given object is available on every node in the system. This translation from an object identifier (in this case, a page identifier) to the corresponding manager constitutes a **global map**. The map must be replicated, i.e., this information must be available at every node. In the preceding example, each node need only examine the node identifier in the address to determine which manager to contact.

Once the manager has been located, it is this entity that maintains the **per-page** (or more generally, **per-object**) **metadata** needed to perform the particular access or to enforce consistency.

Thus, there are two considerations with respect to the organization of metadata in a DSM system.
  * The metadata for the individual objects or pages is **partitioned** across the home nodes (i.e., the management nodes) in the system.
  * In order to quickly locate the manager for a particular data item, the information mapping an object identifier to its manager must be **replicated** across all of the nodes in the system.

***N.B.*** In the example discussed thus far, certain bits of the address were implicitly used to identify the node. Consequently, for each page, there is a *fixed* manager uniquely determined by the page identifier.

For greater flexibility, the object identifier can be used to index into a **mapping table**. In this case, the mapping table constitutes the global map at each node, and each entry in the table encodes a manager node. Given a particular object or page identifier, some bytes of the identifier, or the result of applying a hash function to the identifier, are used to index into the table. The entry at that location then identifies the manager for the page.

The advantage of this approach is that if it becomes necessary to change the manager for a particular object (e.g., because the original manager failed or because the system needs to be rebalanced), it is sufficient to update the mapping table. The object can continue to be identified in exactly the same manner as before the change in manager.

## 16. Implementing DSMs

<center>
<img src="./assets/P04L03-025.png" width="650">
</center>

Given the preceding description of a possible DSM architecture, consider some of the issues involved in its implementation.

One consideration is that the DSM layer must be able to **intercept** accesses to the shared state. In particular, it is necessary to:
  * Determine whether an access is local or remote and, if necessary, trigger the transmission of messages requesting access to the remote state.
  * Detect an update to a locally controlled portion of the distributed shared memory and trigger any necessary coherence messages.

However, it is desirable to avoid these overheads when accessing local, non-shared pages (or more generally, non-shared state). Ideally, it should be possible to dynamically *engage* the DSM layer to intercept memory accesses and determine what actions to take, and to *disengage* it when accessing pages that are strictly local to a particular node.

<center>
<img src="./assets/P04L03-026.png" width="650">
</center>

To accomplish this, a DSM implementation can take advantage of the hardware support available at the level of the **memory management unit (MMU)**.

Recall that if the hardware MMU does not find a valid mapping for a particular virtual address in the page table, it will trap into the operating system. Similarly, the hardware will cause a trap upon detecting an attempt to modify a write-protected page. Consider how these two mechanisms can be used to implement DSM.

For an access to **remote memory**, there will be no valid mapping from the local virtual address to the remote physical address. Consequently, the hardware generates a trap. Upon determining the reason for the trap, the operating system passes the relevant page information to the DSM layer, which in turn sends the message requesting the remote access.

Similarly, whenever data is **cached** at a particular node, the DSM layer can ensure that the cached contents are write-protected. An attempt to modify these contents will then cause a trap, transferring control to the operating system. The operating system can pass the relevant information to the DSM module, which in turn triggers the requisite coherence operations.

In implementing a DSM system, it may also be useful to take advantage of other information already maintained by the memory management mechanisms of the operating system and underlying hardware. For instance, information regarding whether a page is dirty, or even whether it has been accessed in the first place, can be used in implementing different coherence mechanisms and consistency policies.

For an object-based DSM implemented at the level of a programming language run-time, similar mechanisms leveraging the underlying operating system services can be used. Alternatively, with compiler support, the entire implementation can be in software. For instance, code can be generated to check, on each object reference, whether the reference is local or remote and whether the object is to be modified.

## 17-21. Consistency Models

### **17. What Is a Consistency Model?**

<center>
<img src="./assets/P04L03-027.png" width="650">
</center>

It has been indicated at several points in this lecture that the details of the design of a DSM system, including when to trigger the coherence mechanisms, depend on the particular **consistency model**. What, then, is a consistency model?

In the context of an application or service that manages distributed state, a consistency model constitutes a guarantee that changes to the state will behave in a particular manner, provided that the upper layers of the software follow a particular set of rules.

For instance, in order for memory to behave correctly, there must be some guarantees regarding the **ordering of memory accesses**. The order in which the operations actually access memory should in some manner reflect how the operations were issued in the first place. Furthermore, when a memory location is read, there should be some guarantee that the value observed reflects what was recently written to that location (i.e., the **propagation/visibility of updates**).

The consistency model guarantees that accesses will be correctly interleaved and updates correctly propagated *provided that* the software adheres to the corresponding rules. This may require that the software use specific APIs when performing updates or requesting accesses, or that it set its expectations according to the guarantees provided by the memory system.

For instance, suppose that the memory system makes no guarantee that updates to a particular memory location will be performed in exactly the order in which they were issued. Given this information, it is up to the programmer to use additional operations (e.g., locking constructs) to obtain the desired behavior.

This is by no means specific to distributed systems. Even on a single CPU, given multiple threads attempting to access a particular memory location, there is no guarantee as to how the accesses of the individual threads will be ordered, or which particular update will be observed when, for instance, thread $n$ reads a shared variable. To achieve stronger guarantees, the software must make use of locks, atomic operations, counters, etc.

Thus, a consistency model specifies how memory will behave, and the upper layers of the software must understand this behavior and set their expectations accordingly. At the same time, the memory layer may export certain APIs (e.g., the aforementioned locking operations) which, if used correctly by the software, permit the memory system to provide stronger guarantees.

<center>
<img src="./assets/P04L03-028.png" width="650">
</center>

In the following discussion of consistency models, timeline diagrams such as the one shown above will be used to indicate when operations occur in *real time*, from the perspective of a neutral external observer who sees all operations instantaneously as they occur.

The notation is as follows:
  * $R_{m_1}(x)$ indicates that the value $x$ was read from memory location $m_1$. In the figure shown above, this is followed at a later point in time by a read of the value $y$ from memory location $m_2$.
  * $W_{m_1}(y)$ indicates that the value $y$ was written to memory location $m_1$. For instance, the write operation shown in the figure ($W_{m_3}(z)$) writes the value $z$ to memory location $m_3$.

***N.B.*** At the start of each of these timelines, all memory is assumed to be initialized to `0`.

### **18. Strict Consistency**

<center>
<img src="./assets/P04L03-029.png" width="650">
</center>

Theoretically, in a perfect consistency model, it would be desirable to have absolute ordering and immediate visibility of all state updates and accesses, in exactly the order in which these operations were performed in real time. This is referred to as **strict consistency**.

With this model, changes are instantaneously visible *everywhere*. For instance, even if the reads of $m_1$ and $m_2$ shown in the figure above were performed immediately following the corresponding writes, they would still return $x$ and $y$, respectively. Regardless of how far away `P3` is from `P1`, `P3` would instantaneously observe that `P1` wrote $x$ to $m_1$.

Furthermore, every node in the system must observe all of the writes performed in the system in exactly the same order. Suppose, for instance, that `P3` is closer to `P2` than to `P1`, and that the time intervals shown above are very small. In reality, it is possible that the message from `P1` conveying the new value $x$ to `P3` would take longer to arrive. Strict consistency does not permit such a delay to affect the observations made by `P3`. Each update must be immediately visible everywhere, and the ordering of the updates must be preserved.

In practice, even in a single shared memory multiprocessor, there are no guarantees regarding the ordering of memory accesses from different cores without the use of additional locking and synchronization primitives. In a distributed system, the additional latency and the possibility of messages being lost or reordered can make such guarantees impossible to provide. Consequently, strict consistency remains a theoretical model, and other consistency models are used in practice.

### **19. Sequential Consistency**

<center>
<img src="./assets/P04L03-030.png" width="650">
</center>

Given the difficulty of achieving strict consistency, the next best alternative at a reasonable cost is **sequential consistency**.

Consider again the example from the preceding section. Suppose that $x$ and $y$ are completely unrelated, i.e., `P2` computed the value of $y$ independently, without any reference to memory location $m_1$. In this case, the two writes need not necessarily appear to have occurred in the particular order shown above.

For instance, as in the preceding example, it is possible for `P3` to observe that the value of $m_1$ has become $x$ and subsequently that the value of $m_2$ has become $y$.

<center>
<img src="./assets/P04L03-031.png" width="650">
</center>

However, it is also reasonable for `P3`, upon accessing $m_1$ at a particular point in time, to observe that its value is still `0` (i.e., `P3` is unaware that the write has occurred), and yet upon subsequently accessing $m_2$ to observe that its value has already been updated to $y$.

This is analogous to what would happen in a regular shared memory system with multiple threads, in the absence of additional controls (e.g., locking or other means of serializing the operations). When the two operations are issued, they will be applied in *some* order, but there is not necessarily any control over which order this will be.

Consequently, provided that the ordering observed is equivalent to *some possible ordering* of the operations had they executed on a single shared memory system, the execution is considered legal under sequential consistency. In particular, memory updates originating from **different processors** may be arbitrarily interleaved.

<center>
<img src="./assets/P04L03-032.png" width="650">
</center>

However, once one process is permitted to observe a particular ordering of the updates, *all other processes* must observe that same ordering.

For instance, in the example shown above, it is not permissible for `P3` to observe the update of $m_1$ to $x$ preceding the update of $m_2$ to $y$, while at the same time `P4` considers $m_1$ to still be `0` when $m_2$ has already been updated to $y$. In this example, from the perspective of `P4`, $m_2$ has been updated before $m_1$.

It would be very difficult to reason about the execution of a program if every processor could observe a completely different ordering of the updates, without the software (or programmer) understanding how and when those updates were reordered.

Thus, under sequential consistency, **all processes observe the same interleaving**. Although this interleaving need not correspond to the actual ordering of the operations in real time, every process in the system observes the same sequential ordering of the operations.

<center>
<img src="./assets/P04L03-033.png" width="650">
</center>

An additional constraint on the interleaving is that updates made by the **same process** cannot be arbitrarily reordered.

For instance, suppose `P1` subsequently writes $z$ to memory location $m_3$. It must not be possible for another process to first observe that $z$ has been written to $m_3$ and only subsequently discover that $x$ was written to $m_1$.

Consider specifically the last two reads by `P4` in the figure above. With respect to the ordering of the two updates by `P1`, these reads are in the correct order. By the time `P4` observes that $m_3$ contains $z$, it already knows that $m_1$ has been updated to $x$.

### **20. Causal Consistency**

<center>
<img src="./assets/P04L03-034.png" width="650">
</center>

Requiring all processes to observe exactly the same ordering of *all* updates may be excessive. For instance, in the first example shown above, `P3` and `P4` may perform completely different, independent computations using the values of $m_1$ and $m_2$. Furthermore, the update to $m_2$ had nothing to do with the value of $m_1$, i.e., the two updates were themselves independent.

Consider, however, the second example. Prior to writing to $m_2$, `P2` read the contents of $m_1$. In particular, the read performed by `P2` immediately prior to the write returned the value written by `P1`. Consequently, there is a flow of information, i.e., a *potential dependence* between these two updates performed on different processors.

Given this dependence, it would be incorrect for `P4` to perceive that $m_2$ was updated to $y$ before $m_1$ was updated to $x$. In the second example, `P4` considers $m_1$ to still be `0` and then discovers that $m_2$ has become $y$. However, the write of $y$ to $m_2$ depends on $x$ having already been written to $m_1$.

It would be very difficult for the software to reason about the behavior of memory if it could not rely on dependencies of this type. In the first example, in which no such dependence exists, it may be perfectly acceptable to tolerate this reordering.

The consistency model providing this behavior is referred to as **causal consistency**. In particular, the model recognizes possible causal relationships between updates and guarantees the correct ordering of *causally related writes*.

<center>
<img src="./assets/P04L03-035.png" width="650">
</center>

Consequently, in the second example, every processor must observe the update of $m_1$ to $x$ before the update of $m_2$ to $y$. In particular, in the execution depicted above, the first read of $m_1$ by `P4` should return $x$. With this change, the execution is causally consistent with respect to the indicated relationship between the updates.

For writes that are *not* causally related (referred to as **concurrent writes** in the context of causal consistency), no such ordering guarantees are made. These updates may appear in arbitrary orders on different processors, as in the first example.

<center>
<img src="./assets/P04L03-036.png" width="650">
</center>

As before, causal consistency also ensures that writes performed by the **same processor** are visible in that same order on the other processors. For instance, in the second example above, `P5` observes the writes by `P1` to $m_1$ and $m_3$ in the order in which they were issued. Again, it would be very difficult to reason about a system in which updates from a single processor could be arbitrarily reordered.

### **21. Weak Consistency**

<center>
<img src="./assets/P04L03-037.png" width="650">
</center>

In the consistency models discussed thus far, memory was accessed exclusively via **read** and **write** operations. In **weak consistency** models, additional operations are available when accessing memory.

In the preceding models, the underlying memory managers (or more generally, state managers) had to determine or infer which updates were important and how to order and propagate information regarding these updates.

For instance, there is no way for the distributed memory managers to determine whether $y$ was actually computed using the value $x$ read from $m_1$. It is quite possible that `P2` simply generated a random value $y$ to write to $m_2$, entirely unrelated to the fact that it had previously read $x$ from $m_1$. Nevertheless, given that `P2` observed this particular update, causal consistency would require every processor to observe the update of $m_1$ to $x$ before the update of $m_2$ to $y$.

Suppose that subsequently, in the same process `P2`, another update is performed, this time writing $z$ to $m_3$. Perhaps $z$ was computed directly from the value read from $m_1$. In this case, there may be a dependence between this latter write and the earlier read, but no such dependence for the write to $m_2$. How can the memory system distinguish between these situations?

To this end, the memory system introduces **synchronization points**. These are operations made available by the underlying memory system to the upper layers of the software. In addition to reading and writing a memory location, the software can explicitly request that the DSM system synchronize (i.e., `sync`).

A synchronization point serves two purposes:
  * Updates performed prior to the synchronization point are made visible to other processors.
  * Updates performed on other processors are made visible to subsequent accesses on the processor performing the synchronization.

Consider the `sync` performed by `P1` immediately after writing $x$ to $m_1$. This does *not* guarantee that the first read of $m_1$ by `P2` will return $x$. Although, from the perspective of an external observer, this read occurs later in real time than both the write and the synchronization by `P1`, `P2` has yet to make any attempt to synchronize with the distributed shared memory. Consequently, `P2` has no guarantee that it will observe the updates performed by others.

Thus, synchronization must be performed both by the process making the updates and by the processes wishing to have a guarantee that they will observe those updates. Once `P2` performs its own `sync`, it is guaranteed to observe the preceding updates to any memory location in the system. In particular, the subsequent read of $m_1$ by `P2` in the figure above is guaranteed to return $x$.

There are several variations of this model.
  * In the example above, a **single synchronization operation** applies to all variables (i.e., the entire shared memory).
  * Different synchronization operations can be associated with **subsets of the state** (e.g., at the granularity of individual pages).
  * The two functions of the synchronization operation can themselves be separated. An **entry** (or **acquire**) operation specifies the point at which a process requires the updates performed by other processors to be visible to it. For instance, at the synchronization point on `P2`, an entry operation can be used to acquire the updates performed by `P1`. Conversely, an **exit** (or **release**) operation specifies the point at which a process makes its own updates available to others. For instance, at the synchronization point on `P1`, only the updates performed by `P1` would be forced out to the other processes.

The intent of these finer-grained operations is to more directly control which messages the underlying state management system (i.e., the DSM layer) sends at a particular point in time. In this manner, it is possible to control the overhead imposed by the DSM layer by limiting the requisite data movement, messages, and coherence operations exchanged among the nodes.

The drawback is that the DSM layer must maintain additional state to keep track of the various operations it supports and how it must behave upon receiving a particular type of request.

In summary, the models that introduce synchronization primitives in addition to the ordinary read and write operations are referred to as **weak consistency models**. While permitting control over certain overheads in the system, they introduce additional overheads associated with supporting these operations.

## 22. Consistency Models Quiz 1 and Answers

<center>
<img src="./assets/P04L03-038.png" width="650">
</center>

Consider the sequence of operations shown above. Is this execution **sequentially consistent**?
  * `YES` - This is a relatively trivial example. All of the write updates/operations in the system are performed by processor `P1`, which are subsequently read by processor `P2`. Furthermore, the updates (i.e., via values $x$ and $y$) are visible in the same order (i.e., $R_{m_3}(y)$ is visible in `P2` *after* the update $R_{m_1}(x)$ is made visible in `P2` first).

## 23. Consistency Models Quiz 2 and Answers

<center>
<img src="./assets/P04L03-039.png" width="650">
</center>

Consider the sequence of operations shown above.

Is this execution **sequentially consistent**?
  * `YES` - Since $m_1 = 0$ is not the result of a particular write operation, both `P3` and `P4` observe that $m_2$ has changed but $m_1$ has not.
    * ***N.B.*** Per instructor's notes clarification, the video erroneously indicates that the answer is `NO` on the basis that since all the processors in the system must observe the *same* order of the events that are occurring on some other processor, then consequently the ordering in `P3` and `P4` is not legal per the sequential consistency model. However, this is incorrect, as the value of $m_1$ is arbitrary in this diagram. This (erroneously described) situation is described more concretely in the next section's quiz activity.

Is this execution **causally consistent**?
  * `YES` - From the figure, $m_1$ and $m_2$ are *not* causally related. However, this is inconsequential, therefore, "by default" this execution conforms correctly to the causal consistency model.

***N.B.*** Observe per the figure that processors `P3` and `P4` observe the updates to $R_{m_2}$ and $R_{m_1}$ in a complementarily reverse manner.

## 24. Consistency Models Quiz 3 and Answers

<center>
<img src="./assets/P04L03-040.png" width="650">
</center>

Consider the sequence of operations shown above.

Is this execution **sequentially consistent**?
  * `NO` - `P4` incorrectly perceives $m_3$ having been updated first, rather than $m_2$.

Is this execution **causally consistent**?
  * `NO` - On `P1`, $R_{m_2}(y)$ (which sees the updated value from `P2`'s operation $W_{m_2}(y)$) occurs *before* $W_{m_3}(z)$; therefore, these operations are potentially causally related. Therefore, every processor in the system must observe that $m_2$ is updated before $m_3$, however, this is not the case, which violates the requirement of causal consistency.

***N.B.*** Observe per the figure that processors `P3` and `P4` observe the updates to $R_{m_2}$ and $R_{m_3}$ in a complementarily reverse manner. `P3` observes both updates $R_{m_2}(y)$ and $R_{m_3}(z)$, however, `P4` only observes $R_{m_3}(z)$ but not $R_{m_2}(y)$ (via $W_{m_2}(y)$ performed by `P2`). Therefore, `P3` (correctly) perceives update to $m_2$ having occurred first, while `P4` (incorrectly) perceives update to $m_3$ having occurred first.

## 25. Consistency Models Quiz 4 and Answers

<center>
<img src="./assets/P04L03-041.png" width="650">
</center>

Consider the sequence of operations shown above. Is this execution **weakly consistent**?
  * `YES` - Although `P2` and `P3` the operations in an arbitrary manner, neither of them synchronize in a manner that forces the underlying distributed shared memory to make any kind of guarantee regarding the updates that it observes. Correspondingly, weak consistency does not make any guarantees regarding the ordering unless explicit synchronization operations are used.

## 26. Consistency Models Quiz 5 and Answers

<center>
<img src="./assets/P04L03-042.png" width="650">
</center>

Consider the sequence of operations shown above. If ignoring the `Sync` operations as shown, is this execution **causally consistent**?
  * `NO` - Causal consistency does ***not*** permit the write operations from a *single* processor to be arbitrarily reordered.

## 27. Lesson Summary

This lecture discussed **distributed shared memory systems** and the mechanisms used to manage the distributed state. In particular, the lecture examined coherence mechanisms and consistency models meaningful in these environments.

***N.B.*** Although the discussion was in the context of memory management, these methods are applicable to other applications responsible for managing distributed, shared state.
