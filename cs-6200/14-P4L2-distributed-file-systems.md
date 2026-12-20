# P4L2: Distributed File Systems

## 1. Preview

This lecture discusses **distributed file systems**, examining the various design decisions to be made in this space. In particular, the lecture will describe the choices made in **NFS**, a popular distributed file system.

Additionally, the lecture will examine the research paper "*Caching in the Sprite Network File System*." This paper is particularly useful in that it provides considerable detail regarding *why* certain design decisions were made in the Sprite file system.

***N.B.*** Although the discussion in this lecture focuses on distributed file systems, many of the methods discussed generalize to other types of distributed services.

Reference Paper: Nelson et al. "*Caching in the Sprite Network File System*" (1988).

## 2. Visual Metaphor

<center>
<img src="./assets/P04L02-001.png" width="600">
</center>

**Distributed file systems** are like distributed storage facilities containing toy parts for a toy shop.

| Characteristic | Distributed Storage Facilities for Toy Parts | Distributed File System |
| :--: | :--: | :--: |
| Accessed via well-defined interface | The toy shop manager reviews storage reports in order to make decisions without having to leave the toy shop in order to directly visit off-site storage facilities | Distributed file systems are accessed via higher level, well-defined interfaces (e.g., the **virtual file system (VFS)** discussed previously [cf. P3L5]), which allows the operating system to take advantage of multiple types of storage devices/machines regardless of where they are (physically) located |
| Focus on consistent state | Distributed storage facilities constantly update their inventories to provide consistent information about the parts that they can deliver, in order to enable the toy shop manager and other workers to accurately determine the inventory levels, delivery times, etc. | Distributed file systems must track state, file updates, cache coherence, etc. when a file is updated by any one of its clients |
| Mixed distribution models are supported | Distributed storage facilities can be configured in different ways (e.g., only storage, both storage and processing services, specialized for specific toys and/or parts, etc.) | A distributed file system can be configured using various different **distribution models** (e.g., replicated vs. partitioned, peer-like systems, etc.) |

## 3. Distributed File Systems

<center>
<img src="./assets/P04L02-002.png" width="650">
</center>

Recall from the previous discussion of file systems (cf. P3L5) that modern operating systems hide the fact that there may be different types of storage devices with different internal file system organizations. This is accomplished by exporting a higher-level **virtual file system (VFS)** interface.

Underneath this interface, the operating system can also hide the fact that there may not even be any local physical storage on the particular machine on which to store the files. Instead, everything may be maintained on a remote machine, in a file system accessed over the network.

In such an environment, the multiple machines involved in providing the file system service together constitute a **distributed file system (DFS)**. In the example shown above, simply having the client (where the data may be cached) and the server (where the data is stored) reside on two different machines suffices to constitute a distributed file system.

## 4. DFS Models

<center>
<img src="./assets/P04L02-003.png" width="650">
</center>

More generally, there are several ways in which a distributed file system can be organized. In the first model, as in the preceding example, the **client** (or clients) and the **file server** reside on different machines.

<center>
<img src="./assets/P04L02-004.png" width="650">
</center>

In a second model, the **file server itself** is distributed across multiple machines. This can be accomplished in several ways.

One possibility is that all of the files are **replicated**, i.e., every file is available on each of the machines. This is useful in the event of a failure, since a replica of the file is available on one of the other servers. Furthermore, this helps with availability inasmuch as the incoming requests can be divided among the different servers.

Another possibility is to divide (i.e., **partition**) the files such that different physical machines store different files. This makes the system more scalable with respect to the number of files that can be stored, since additional machines can simply be added as more storage is needed.

Consider the corresponding situation in the replicated model. Each server must still store *all* of the files. Consequently, in order to scale the file system to accommodate more files, it would be necessary to purchase machines with larger disks. At some point, a limit will likely be reached, whereas in the partitioned model it is possible to continue adding machines.

Finally, the two approaches can be combined. For instance, the files can be partitioned, and each of the partitions can then be independently replicated across multiple machines. Many of the file systems used for big data by companies such as Google and Facebook employ this approach.

<center>
<img src="./assets/P04L02-005.png" width="650">
</center>

In yet another model, files can be stored on and served from *all* of the machines in the system. This blurs the distinction between client and server machines. In particular, all of the nodes are **peers**, inasmuch as they are all responsible both for maintaining the shared files and for providing the file system service. Each peer assumes some portion of the load by servicing some of the requests, likely those pertaining to files stored locally on that machine.

This lecture will focus primarily on the first model (i.e., clients and a separate server machine), particularly with respect to **caching** and **consistency management** in such environments.

***N.B.*** The next lecture will discuss the more general problem of managing distributed state when multiple peer nodes are jointly involved in the management of that state. Although the example used there will be memory, there are many similarities between the mechanisms for distributed memory management and those applicable to distributed file management in this latter model.

## 5. Remote File Service: Extremes

<center>
<img src="./assets/P04L02-006.png" width="650">
</center>

Consider the different ways in which a **remote file service** can be provided, assuming for the following discussion that there is one client and one server.

At one extreme is the **upload/download** model. When the client wishes to access a file, it downloads the *entire file*, performs the operations on the file locally, and, upon completing these operations, uploads the file back to the server. This is similar to the behavior of FTP servers, or even of version management systems such as SVN.

The benefit of this model is that once the client has the file, all of the operations on the file can be performed locally, and therefore quickly. However, there are two drawbacks to this approach.
  * The client must download the entire file even if it wishes to access only a small portion of the file or make only a small modification to it.
  * The server relinquishes control over access to the file. Once the server gives the file to the client, it has no knowledge of what the client is doing with the file or when it will get the file back. This makes certain operations related to *sharing* the file more difficult to perform.

<center>
<img src="./assets/P04L02-007.png" width="650">
</center>

At the other extreme is **true remote file access**. In this model, the file remains on the server, and *every* operation (i.e., every read and every write) must go to the server. The client makes no attempt to take advantage of its local buffer cache, local disks, etc.

The benefit of this approach is that the server has complete knowledge of, and control over, how the clients are accessing and modifying the shared state (i.e., the shared files). This simplifies maintaining the consistency of the file system state, e.g., ensuring that multiple clients are not simultaneously overwriting the same portions of a file.

The drawback is that every single file operation incurs the latency of accessing the remote machine over the network. Observe that this cost is incurred even when clients are simply reading repeatedly from a *read-only* file. Furthermore, the resources available locally at the client for caching the file go unused.

Finally, since every file operation goes to the server, the server can very quickly become overloaded. Consequently, a single server can support only a limited number of clients, thereby limiting the **scalability** of the file system.

## 6. Remote File Service: A Compromise

<center>
<img src="./assets/P04L02-008.png" width="650">
</center>

The preceding two models represent two extremes. In practice, it makes sense to allow clients to take advantage of their local memories and local disks to store at least those portions of a file on which they are working.

For instance, clients can download the particular blocks of the file that they are accessing. It is even possible to apply some of the same **prefetching** techniques used in regular file systems when prefetching blocks from disk into the in-memory cache.

This has two benefits. First, the latency of file operations that access these locally stored (i.e., **cached**) portions of the file is reduced. Second, since some operations can now be performed entirely on the client machines, some of the load is removed from the server. Consequently, the server becomes more scalable.

However, once clients are permitted to store portions of a file locally and to perform operations on the file, including modifications, it becomes necessary for the clients to interact with the server for two reasons:
  1. The clients must notify the server of any modifications that they themselves have made to the file.
  2. The clients must ascertain from the server whether any of the files that they have cached locally have been modified by *someone else*.

These interactions must occur with some reasonable frequency, so that changes are discovered in a timely manner.

An advantage of this approach over the upload/download model is that the server is still involved. It has some insight into what the clients are doing and some control over which accesses should be permitted. Consequently, it is easier to maintain **consistency**.

However, this increases the complexity of the file server, which must now perform additional tasks and maintain additional state in order to provide the requisite consistency guarantees. Furthermore, in arriving at a practical implementation of this model, it may be necessary for clients to understand somewhat different **file-sharing semantics** from those to which they are accustomed in a typical local file system.

## 7. Stateless vs. Stateful File Server

<center>
<img src="./assets/P04L02-009.png" width="650">
</center>

Before considering the design and implementation challenges associated with the preceding models of remote file service, it is useful to distinguish between **stateless** and **stateful** file servers.

A **stateless file server** maintains no information regarding which clients are accessing which files, how many different clients are being serviced, etc. Consequently, each request must be *self-contained*, i.e., it must include all of the parameters describing the file being accessed, the absolute offset within the file, any data to be written, etc.

This approach is suitable for either of the extremes discussed previously (i.e., upload/download or true remote file access). However, consider the more practical model that relies on caching. Without maintaining state, the server cannot perform the consistency management required in that model. This is one of the principal drawbacks of the stateless approach, since it precludes the use of an important performance optimization (i.e., caching). Additionally, given that each request must be self-contained, more bits must be transferred to describe each request.

Conversely, since the server maintains no such state, no server-side resources are consumed in maintaining it (i.e., no memory to store the state and no CPU cycles to ensure that it remains consistent).

The most important benefit of this approach is its **resilience to failures**. Given that the server is stateless and that each request is self-contained, if the server crashes, it need only be restarted in order to continue servicing subsequent client requests. Clients will have to reissue any requests that have timed out, but ultimately should receive the same responses as if the server had not failed. No other special recovery actions are required of either the clients or the server in this model.

A **stateful file server** maintains information regarding the clients in the system, which files they are accessing, the types of accesses they are performing (e.g., reads vs. writes), etc. For instance, for each file, the server may track which clients have portions of the file cached, which clients have recently read or written to the file, etc.

Maintaining this state permits the server to support several types of functionality.
  * **Caching and consistency management** - The server can allow data to be cached while at the same time providing consistency guarantees.
  * **Locking** - The server can keep track of whether a file is locked and, if so, which client has locked it.
  * **Incremental operations** - For instance, a client can request to read the *next* kilobyte of data from a file. In a stateless design, there is no notion of what constitutes the "next" kilobyte. Each request must fully specify the file handle, offset within the file, etc.

The difficulty with this approach is that, in the event of a failure, the state maintained by the server must be recovered in order for the file system as a whole to remain in a consistent state. This requires more complex mechanisms (e.g., checkpointing the state) so that it is possible to reconstruct what the clients were doing prior to the failure.

Furthermore, there are run-time overheads associated with maintaining this state and executing the necessary consistency protocols. Precisely what these overheads are depends on the details of when and how caching is permitted and on the consistency requirements that the distributed file system must support.

## 8. Caching State in a DFS

<center>
<img src="./assets/P04L02-010.png" width="650">
</center>

## 9. File Caching Quiz and Answers

Where can **files** or **file blocks** be cached in a distributed file system (DFS) with a **single server** and **many clients**?
  * This caching can occur in several locations, including:
    * As the files or file blocks are brought in from the server to the clients, they can be present in the **clients' memory** as part of their **buffer cache**. This is what regular (i.e., non-distributed) file systems do when retrieving files from the local disk.
    * Clients can also store cache components on their their **local client storage devices** (e.g., hard disk drives, solid state drives, etc.). In this case, it may be generally faster to retrieve portions of the file from the local storage rather than retrieval over the network from the remote file system.
    * Finally, the file blocks can also be cached on the **server-side**, in the **buffer cache** of the file server machine's memory. However, the usefulness of this approach (i.e., the hit rate on the buffer cache) will depend on how many clients are accessing the server simultaneously, as well as how their requests are interleaved. If there is high request interleaving then the buffer cache may prove to not be particularly useful, due to a loss of locality among the accesses originating from the many clients.

## 10. File Sharing Semantics on a DFS

<center>
<img src="./assets/P04L02-011.png" width="650">
</center>

<center>
<img src="./assets/P04L02-012.png" width="650">
</center>

## 11. DFS Data Structure Quiz and Answers

Consider a **distributed file system (DFS)** that is implemented via a **server-driven mechanism** and with **session semantics**. Given this design, which of the following items should be ***included*** in the **per-file data structures** maintained by the **server**? (Select all that apply.)
  * readers
    * `APPLIES`
  * current writer
    * `DOES NOT APPLY`
  * current writers
    * `APPLIES`
  * version number
    * `APPLIES`

***N.B.*** Here, a "server-driven mechanism" means that the server pushes any invalidations to the client, and "session semantics" means that any changes made to a file will become visible when the file is closed (i.e., when the session is closed) and when a subsequent client opens the file (thereby starting a new session).

**Explanation**: Since it is possible for overlapping sessions to see *different* versions of the file, it is possible to have concurrent writers. Session semantics does not specify what occurs when *all* of these writers close the same file (e.g., one of the modified versions becomes the new version of the file, modifications are merged, an error is raised back to the client for conflict resolution, etc.), therefore sensible information to track by the server on a per-file basis in such a distributed file system include the current readers of the system, as well as all of the current concurrent writers. It is also sensible to track the version number of the file to track state between the clients and the server (i.e., older vs. newer/newest version of the file).

## 12. File vs. Directory Service

<center>
<img src="./assets/P04L02-013.png" width="650">
</center>

As discussed on several occasions throughout this course, understanding the **workload** (in this case, the pattern of accesses to the files) is important in designing and optimizing a particular solution.

For instance, in designing a system to support particular file-sharing semantics, it is necessary to understand how frequently the files are shared, how frequently they are written to, and how important it is to maintain a consistent view of the particular type of file being accessed. Given these properties of the workload, the file system should be designed so as to **optimize for the common case**.

<center>
<img src="./assets/P04L02-014.png" width="650">
</center>

One consideration, however, is that a file system has two types of files, namely **regular files** and **directories**. The access patterns for these two types of files often differ considerably with respect to locality, the lifetimes of the files, their size distributions, how frequently they are accessed, etc.

Consequently, it is not uncommon to treat the two types of files differently. For instance, one set of file-sharing semantics may be adopted for regular files and another for directories. Alternatively, even if periodic updates are used for both, one may choose to perform less frequent write-backs for regular files than for directories. Such a decision might be based on the observation that directories are more frequently shared than the individual files contained therein.

Later in this lecture, the choices made with respect to these two types of files will be examined in the context of NFS and Sprite.

## 13. Replication and Partitioning

<center>
<img src="./assets/P04L02-015.png" width="650">
</center>

Before considering concrete examples of distributed file systems, recall one additional dimension of the design space. In addition to distributing the clients and the server across different machines, the file server itself can be distributed via **replication** or **partitioning**.

With **replication**, the file system is replicated across multiple machines such that each machine holds an exact replica of *all* of the files in the system. Client requests can therefore be load balanced across all of the replicas. This can improve performance and availability, inasmuch as the system can respond to requests more quickly. Furthermore, the system is more fault tolerant, since, upon failure of one replica, the remaining replicas can continue to serve the data for all of the files.

The drawback is that writes (i.e., operations that update the file system state) become more complex. In addition to maintaining consistency between the clients that may have cached the file and the servers, it is now necessary to maintain consistency *among the replicas*.
  * A simple solution is to force each write to every replica, and only after this is done return to the client indicating that the write has completed. Clearly, this slows down all writes.
  * Alternatively, a write can be applied to a single replica, with a background process subsequently propagating the write to the other replicas asynchronously.

If there are differences in the state of a file among the replicas, these differences must be resolved. For instance, a simple **voting** mechanism can be used, whereby all of the servers vote and the majority wins. There are numerous other techniques for resolving such differences, beyond the scope of this course.

With **partitioning**, each machine maintains only a portion of the file system state (i.e., a subset of the files in the system). Various criteria can be used in determining how to partition this state.
  * For instance, files can be partitioned based on their names, with files from `a` through `m` residing on one machine and those from `n` through `z` on another.
  * Alternatively, different directories can be stored on different machines, thereby partitioning the hierarchical namespace corresponding to the directory tree.

Compared with a single-server implementation, each server now holds fewer files and can respond to requests for those files more quickly, thereby appearing more available.

The most important benefit of partitioning is the increased **scalability** with respect to the size of the file system (i.e., the total size of all of the files stored therein). With replication, since each server must hold all of the files, the size of the file system is limited by the capacity of a single machine. With partitioning, to increase the size of the file system, additional machines can simply be added. Furthermore, a write to a particular file remains local to a single machine, greatly simplifying this operation compared with the replicated case.

One of the principal drawbacks of partitioning is that, upon failure of a machine, the portion of the file system stored on that machine becomes inaccessible. Additionally, load balancing is more difficult, since the access patterns of the individual files must be taken into consideration. For instance, a file that is accessed frequently by most of the clients in the system can give rise to a **hot spot**.

Finally, these techniques can be **combined** by partitioning the files into groups (or volumes) and replicating each group, potentially to a different degree.
  * For instance, read-only files can be placed in a separate partition from files that are also written to, and the read-only partition can be replicated to a greater degree.
  * Alternatively, smaller partitions can be used for frequently accessed files and larger partitions containing more files for less frequently accessed files. Different degrees of replication can then be selected for these partitions so that the expected number of client requests is approximately the same for each machine.

## 14. Replication vs. Partitioning Quiz and Answers

Consider **server machines** that hold `100` files each. Using `3` such machines, a distributed file system (DFS) can be configured using **replication** or **partitioning**.

How many **total files** can be stored in the replicated vs. the partitioned DFS?
  * Replicated DFS
    * `100` - By inspection, each machine holds the same files.
  * Partitioned DFS
    * `300` - Each machine can hold `100` files, and there are `3` such machines. Therefore, all else qual, the partitioned DFS can hold more files.

What is the **percentage** of the total files that are lost if one machine fails in the replicate vs. the partitioned DFS? (Round to the nearest percentage.)
  * Replicated DFS
    * `0` - By inspection, redundancy provided by the replicated DFS ensures that the remaining two machines maintain integrity of the files.
  * Partitioned DFS
    * `33%` - A third of the files are lost, since the files are distributed across three machines in the partitioned DFS. Therefore, there is a trade-off in poorer fault-tolerance with a partitioned DFS.

These comparisons demonstrate why generally a ***mixed*** approach (i.e., combining replicated DFS ***and*** partitioned DFS) provides greater flexibility with respect to both size and resiliency.

***Reference Equations***:
  * **total files formula**
```
files_stored_per_machine * number_of_machines
```
  * **percentage lost formula**
```
(files_lost_per_single_failure / total_files) * 100%
```

## 15. Networking File System (NFS) Design

<center>
<img src="./assets/P04L02-016.png" width="650">
</center>

Consider now a particularly popular distributed file system, **NFS (Network File System)**, so named because the clients access the remote server over a network. NFS was another contribution of the systems researchers at Sun. In fact, one of the motivations for developing protocols such as RPC was to facilitate the use of NFS.

The figure shown above depicts the architecture of NFS.

<center>
<img src="./assets/P04L02-017.png" width="650">
</center>

Clients request access to files via the **virtual file system** interface, using the same types of file descriptors used to access files on local storage.

The VFS layer determines whether the file belongs to the local file system or whether the request must be passed to the **NFS client** in order to access the remote file system.

<center>
<img src="./assets/P04L02-018.png" width="650">
</center>

The NFS client interacts via **RPC** with the **NFS server** residing on the remote machine (i.e., the machine on which the files are actually stored).

<center>
<img src="./assets/P04L02-019.png" width="650">
</center>

The NFS server accepts the request and formulates the corresponding file system operation, which it issues to its local VFS. From there, the operation is passed to the local file system managing the underlying local storage.

Observe that, on the server machine, a request originating from the NFS server module is serviced in the same manner as any other file system operation originating from an application executing on that machine.

<center>
<img src="./assets/P04L02-020.png" width="650">
</center>

Upon receiving a request from the client to open a file, the NFS server creates a **file handle**. This is a sequence of bytes encoding information about both the server machine and the file local to that server.

The file handle is returned to the client machine, where it is maintained by the NFS client. Subsequently, whenever the client application accesses the file stored on the remote server via NFS, internally this file handle is passed with *each* request.

<center>
<img src="./assets/P04L02-021.png" width="650">
</center>

If the file is deleted, an attempt to use this handle results in an error, since the information to which the handle refers is now **stale** (i.e., no longer valid). An attempt to access the file will also result in an error if the server machine fails.

<center>
<img src="./assets/P04L02-020.png" width="650">
</center>

Consider now how the file data itself is transferred between the client and server machines.
  * For a **write** operation issued by the client, the data to be written to the file is carried as part of the RPC *request* from the client to the server.
  * For a **read** operation, the blocks of data read from the file constitute the *results* of the RPC issued by the client to the server. As such, they are passed back to the NFS client and ultimately to the application that issued the read.

## 16. NFS File Handle Quiz and Answers

In the previous section, it is indicated that a **file handle** can become "**stale**". What does this mean? (Select the best option.)
  * The file is outdated
    * `INCORRECT` - This implies that the file has been written by another entity, since a particular client successfully acquired the file handle in the first place. Therefore, this may be a consistency-related issue, but this does not pertain to returning a *stale* file handle.
  * The remote server is not responding
    * `INCORRECT` - This is a remote procedure call (RPC) layer error. If the server is not responding, this is not necessarily related to the actual ability to access a file at some point in time on the server machine; instead, this could be due to a network issue.
  * The file on the remote server has been removed
    * `CORRECT`
  * The file has been open for too long
    * `INCORRECT` - Such a "timeout" issue does not necessarily pertain to "staleness" of the file handle itself.
      * *N.B.* Some distributed file systems provide specific time windows over which a client is allowed to keep a file open, however, this is not a particular characteristic of the Network File System (NFS).

## 17. NFS Versions

<center>
<img src="./assets/P04L02-022.png" width="650">
</center>

NFS has been in use since the 1980s and has undergone several revisions. Two popular versions included with Linux distributions at the time of the lecture are **NFSv3** and **NFSv4**.

A fundamental difference between these two versions is that, according to the protocol specifications, NFSv3 is **stateless**, whereas NFSv4 is **stateful**. Consequently, NFSv4 supports operations such as client-side caching and file locking by design. Although the NFSv3 protocol is stateless, actual implementations typically incorporate additional modules to support file caching and locking.

Consider the **caching semantics** in NFS. For files that are not accessed concurrently, NFS behaves according to **session semantics**. Upon closing a file, all changes made to the file are flushed to the remote server. Upon opening the file, a check is performed and, if necessary, the cached portions of the file are updated by bringing in the newer versions.

As an additional optimization, NFS also supports **periodic updates** to check for changes to a file on which a client is working. These periodic updates can violate session semantics when multiple clients are concurrently updating the file.

The intervals at which the checks are performed are configurable. The default values discussed in the lecture are:
  * `3 seconds` for regular files
  * `30 seconds` for directories

The rationale for these values is that directory files are modified less frequently and, when they are modified, the changes are easier to merge. Consequently, checks for changes to directories can be performed less frequently than for regular files while still maintaining consistency.

NFSv4 additionally incorporates a **delegation** mechanism, whereby the server delegates to a client the right to manage a file for a period of time. In this manner, the update checks described previously can be avoided.

Given server-side state, NFS can also support **locking**. In particular, NFS employs a **lease-based** mechanism. When a client acquires a lock, the server assigns a period of time for which the lock is valid. It is the client's responsibility to either release the lock within this period or explicitly extend the duration of the lease.

Consider the utility of this mechanism in the event of a client failure. Once the server determines that the lease associated with the failed client has expired, it can assign the lock to another client. Upon recovering (e.g., when network connectivity is reestablished), the original client can determine that its lease has expired and that it no longer holds a valid lock. Any changes it was attempting to make must be redone, since it no longer had exclusive access in making those changes.

NFSv4 also supports more sophisticated mechanisms than a basic lock. For instance, it supports a form of reader/writer locking referred to as **share reservation**, along with mechanisms for upgrading from a reader to a writer of a file and vice versa.

## 18. NFS Cache Consistency Quiz and Answers

Which of the following **file-sharing semantics** are supported by Network File System (NFS) and its **cache consistency mechanisms**? (Select the correct option.)
  * UNIX
    * `INCORRECT` - NFS is a distributed file system, therefore there is no guarantee that update to a file(s) is immediately visible.
  * session
    * `INCORRECT`
  * periodic
    * `INCORRECT`
  * immutable
    * `INCORRECT` - NFS allows for file modification.
  * neither
    * `CORRECT`

***Explanation***: In principle, NFS attempts to perform session semantics (in the sense that updates made to a file are flushed back to the server when the file is closed, and in that for a file open operation the client can check with the server to determine whether the file has been updated in order to make a corresponding update to the cached file), however, additionally the NFS can be configured to have the client and the server perform periodic checks for intermediate updates made to a file *during* the session itself. Furthermore, the frequency with which this occurs can also be configured (including completely disabled); therefore, NFS always has session semantics behavior, however it additionally can have periodic semantics, so it has **neither** purely session nor purely periodic file-sharing semantics by default (but rather depends on its specific configuration).

## 19. Sprite Distributed File System

<center>
<img src="./assets/P04L02-023.png" width="650">
</center>

Consider now another distributed file system, **Sprite**, and the decisions made in Sprite with respect to consistency protocols.

***Reference***: Nelson et al., "*Caching in the Sprite Network File System*."

This is an older paper describing a research distributed file system. Unlike the preceding discussion of NFS, the system described in the paper was a research effort, although at the time it was actually built, deployed, and used at UC Berkeley.

Of particular interest in this paper is the detailed explanation of the **usage and file access patterns** that motivated the design of Sprite. The authors used trace data gathered from users of a real distributed file system to determine what types of file accesses occurred in practice. Based on these observations, they were able to identify the design requirements for a distributed file system and to justify the particular decisions made in Sprite.

## 20. Sprite DFS Access Pattern Analysis

<center>
<img src="./assets/P04L02-024.png" width="650">
</center>

The authors of "*Caching in the Sprite Network File System*" studied the manner in which files were accessed in the file system in use in their department. This was a production system used for a variety of tasks. Consider the observations made in this study and their implications for the design of Sprite.

First, **`33%` of all file accesses were writes**. Consequently, caching could be an important mechanism for improving performance, inasmuch as two-thirds of the operations could benefit from caching. What, however, should be done with respect to the remaining one-third of the accesses?

With a **write-through** policy, every write would go back to the server. Consequently, one-third of all file accesses would be unable to take advantage of the presence of a local cache on the client machine. Thus, although caching appeared to be a useful policy for Sprite, write-through would be insufficient.

One alternative considered by the authors was to use **session semantics**. In this case, it would be necessary to write back the changes when the file is closed, as opposed to whenever the file is updated. However, consider the following two observations:
  * `75%` of the files were open for less than half a second.
  * `90%` of the files were open for less than ten seconds.

Consequently, even with session semantics, it would be necessary to perform updates to the remote server within half a second for many of the files, and within ten seconds for the vast majority of the files. This would still result in a considerable number of interactions with the remote file server, which is precisely what the authors wished to avoid.

An additional observation was that much of the data was **deleted shortly after being created**. In particular, in the trace:
  * `20-30%` of the newly created data was deleted within `30 seconds`.
  * `50%` of the newly created data was deleted within `5 minutes`.

Finally, **file sharing was rare**. Situations in which multiple clients were working on the same file at the same time occurred relatively infrequently.

Given these observations, the authors concluded that forcing a **write-back on close**, as in the case of session semantics, was unnecessary. In particular, given how infrequently files were shared and how much of the data was deleted shortly after its creation, there appeared to be little benefit in forcing the data back to the server upon closing the file if the file was simply going to be deleted.

Clearly, such a policy is less conducive to concurrent access to a file by multiple clients. However, given that file sharing was rare, there was little reason to *optimize* for this case. Observe that the authors did in fact encounter some file sharing. Consequently, in order for the distributed file system to be useful, it was still necessary to *support* the case in which files were actually shared.

## 21. Sprite DFS from Analysis to Design

<center>
<img src="./assets/P04L02-025.png" width="650">
</center>

Based on the preceding workload analysis, the authors made the following design decisions in Sprite.

First, Sprite supports **caching** with a **write-back** policy. Every `30 seconds`, the client writes back those modified blocks that have *not* been modified within the preceding `30 seconds`.

The intuition is that a block that has been modified more recently is likely to continue to be modified, i.e., the client is still working on that particular portion of the file. Consequently, it makes sense to wait until the client has finished working on that portion of the file before writing the block back to the server. In this manner, the same blocks need not be sent repeatedly to the server.

***N.B.*** The choice of the `30`-second threshold is directly related to the preceding observation that a considerable amount of newly created data is deleted within `30 seconds`.

When another client wishes to open a file being written by a client, the server contacts the writer and collects all of the outstanding **dirty blocks**. Recall that there is no explicit write-back on close. Consequently, it is quite possible for a client to have finished working on a file and closed it, and yet still have modified blocks of that file in its cache.

Observe that, with this policy, a file may be opened, modified, closed, reopened, modified, closed, etc., multiple times before any of the data is actually written back to the server. This is one way in which Sprite optimizes the `33%` of file accesses corresponding to writes.

In order for this to work, *every* `open` operation must go to the server. Consequently, **directories cannot be cached** on the client. The client cannot perform directory-related operations (e.g., looking up, opening, or creating a file) using only its local cache. It must contact the server.

Finally, in the rare cases in which concurrent writes do occur, Sprite completely disables caching for that file, and all writes are serialized at the server.

<center>
<img src="./assets/P04L02-026.png" width="650">
</center>

In summary, Sprite distinguishes between two situations with respect to file sharing.
  * **Sequential write sharing** - The writes do not occur concurrently, i.e., over time the clients take turns writing to the file. In this case, Sprite permits caching and provides sequential file-sharing semantics.
  * **Concurrent write sharing** - Upon determining that multiple clients wish to write to the file concurrently, Sprite disables caching for that file altogether.

Given the infrequency with which the latter situation occurs, the corresponding performance penalty is not significant.

## 22. File Access Operations in Sprite

<center>
<img src="./assets/P04L02-027.png" width="650">
</center>

To illustrate the policies employed in Sprite, consider the sequence of file accesses shown above. In the process, consider what state must be maintained at the server and at each of the clients in order to provide the requisite file-sharing semantics.

Suppose that initially there are `n` clients accessing the file for reading (`R1`, ..., `Rn`) and one client accessing the file for writing (`W1`). All of the `open` operations go through the server, which permits all of these accesses.

All of the clients, both readers and writer, are permitted to cache blocks of the file. The writer must keep track of when each block of the file was modified in order to enforce the write-back policy (i.e., every `30 seconds`, write back the blocks that have not been modified in the preceding `30 seconds`). Consequently, it is necessary to maintain **timestamps**.

The writer may repeatedly close the file and subsequently decide to reopen it to make additional modifications. Although the contents of the file are cached locally at the writer, the `open` must still go to the server. At this point, the writer must be able to check quickly with the server whether its cached version corresponds to the version seen by the server. Consequently, it is also necessary to maintain a **version number**.

Thus, to support these operations, each **client** must maintain the following information on a per-file basis:
  * Whether the file is cached
  * Which blocks of the file are cached
  * For each dirty block, when it was last modified (for purposes of write-back)
  * The version number of the file

The **server** also maintains per-file information, including the current readers, the current writer, and the current version of the file.

Suppose now that, at some point *after* `W1` has closed the file, a second writer, `W2`, wishes to access it. This is an example of **sequential sharing**, since the two writers are not attempting to write to the file at the same time.

The server contacts the last writer of which it is aware (i.e., `W1`) to collect all of the dirty blocks. Observe the utility of having `W1` keep track of precisely which blocks are dirty. Since `W1` has closed the file, the server updates the version information and records `W2` as the current writer of the file. At this point, `W2` can proceed to cache the file.

Suppose that while `W2` still has the file open and is modifying it, a third writer, `W3`, wishes to write to the same file. This is the relatively rare situation referred to in Sprite as **concurrent sharing**, i.e., `W2` and `W3` are attempting to write to the file at the same time.

As before, upon receiving the request, the server contacts the last writer (in this case, `W2`) to collect the dirty blocks. In contacting `W2`, however, the server also determines that `W2` has *not* closed the file. Consequently, `W2` writes back all of the dirty blocks and the server marks the file as **not cacheable**, thereby disabling caching of this file for *all* clients.

Both `W2` and `W3` can continue accessing the file. However, they can no longer use their client-side caches, and all accesses to the file must go to the server. Accordingly, it makes sense for the server to maintain an additional piece of per-file information, namely whether the file is **cacheable**.

When one of the two writers (`W2` or `W3`) closes the file, the server will observe the `close` operation, since at this point every operation goes to the server. The server can then reset the cacheable flag to indicate that the file can once again be cached. Consequently, the remaining clients can resume caching the file and benefit from the corresponding performance improvement.

Thus, a distinguishing feature of Sprite is that it **dynamically enables and disables caching** depending on whether the clients exhibit sequential or concurrent write sharing.

## 23. Lesson Summary

This lecture discussed **distributed file systems**, in particular caching and the accompanying mechanisms for optimizing file access performance while maintaining meaningful file-sharing semantics.

The lecture examined the specific design decisions made in NFS and Sprite. In the case of Sprite, it additionally examined how the design was motivated by observations regarding file usage and file access patterns.
