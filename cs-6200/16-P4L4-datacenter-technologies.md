# P4L4: Datacenter Technologies

## 1. Preview

This final lecture provides a brief, high-level overview of some of the technical challenges and technologies pertinent to popular **Internet-scale applications** and the underlying **datacenter systems** that support their execution.

The space of datacenter technologies is sufficiently vast and dynamic that it would be infeasible to cover it in any substantial technical depth in a single lecture. In fact, there are several courses at Georgia Tech that devote a considerable portion of their content to these topics. The intent here is to provide some context in which to understand how the mechanisms discussed earlier in this course apply to these problems and to the technologies in popular use.

In particular, this lecture will discuss:
  * Typical **multi-tier architectures** for supporting Internet-scale services and applications, and the challenges associated with managing these architectures
  * **Cloud computing**, and its role in addressing some of the limitations of the traditional approaches
  * Some of the key technologies that shape the cloud computing landscape and enable considerable scale and flexibility in processing large amounts of information

## 2. Datacenter Quiz and Answers

How many datacenters are there worldwide as of 2011?
  * `510,000`

How much total area is required to house all of the world's datacenters as of 2011?
  * `285.5 million ft`<sup>`2`</sup>

***Reference***: [*How Many Data Centers?*](https://www.datacenterknowledge.com/archives/2011/12/14/how-many-data-centers-emerson-says-500000/)

## 3. Internet Services

<center>
<img src="./assets/P04L04-001.png" width="650">
</center>

In the context of datacenters, consider first **Internet services**. An Internet service is any type of service accessible via a web interface (e.g., checking the current weather conditions at weather.com, performing a search or checking email via Google's search and mail services, performing an online banking transaction, making a flight reservation, etc.).

Typically, end users access these services by issuing web requests via their web browsers and subsequently receiving a response. Most commonly, the services themselves are composed of three components.
  * **Presentation** - Interfaces with the end users, and is typically responsible for the static content associated with the layout of the web page.
  * **Business logic** - Incorporates all of the processing specific to the particular business, including the generation of dynamic, user-specific content.
  * **Data storage and management** - Handles the storage and management of the data, typically in a database.

These components are commonly referred to as the **presentation**, **business**, and **database tiers**, respectively.

<center>
<img src="./assets/P04L04-002.png" width="650">
</center>

Although these are distinct components, they need not be implemented as separate processes executing on separate machines. The appropriate choice depends on the complexity of the service, its resource requirements, the expected load, and the underlying technologies used in implementing the service.

For instance, the Apache HTTP web server can implement the presentation logic by serving static content. Additionally, as part of the *same process*, PHP modules can be used to perform the PHP processing required to generate dynamic content.

There are numerous open-source and proprietary solutions providing technologies for each of these tiers. In putting together an application using these tiers, various **middleware** components are used to provide commonly needed functionality (e.g., messaging services, service configuration and management, security, accounting, persistence guarantees, recovery management, etc.).

***N.B.*** For services organized as multiple processes, communication among these processes is performed via some form of **inter-process communication (IPC)** (e.g., RPC, or RMI for Java-based architectures). Additionally, when the processes execute on the same machine, optimizations based on shared memory can be used. These are examples of the applicability of the inter-process communication mechanisms discussed earlier in this course to actual deployments of Internet services.

## 4-6. Internet Service Architectures

### **4. Introduction**

<center>
<img src="./assets/P04L04-003.png" width="650">
</center>

For services that must handle high or variable request rates, it becomes necessary to select a configuration involving multiple processes, potentially deployed on multiple nodes. In particular, multi-process configurations provide the most straightforward means of dealing with increases in the incoming request rate.

In such cases, the deployment of the service is **scaled out** by launching the same service on multiple machines. Accordingly, these are referred to as **scale-out architectures**.

A typical architecture is organized as shown in the figure above. A front-end **dispatcher** (or **load balancer**) routes each incoming request to an appropriate or available machine implementing the Internet service. This is somewhat analogous to the **boss-worker** pattern discussed previously in the context of structuring multithreaded parallel programs.

One possibility is that each node is capable of performing any of the steps involved in processing a request, and can handle any request that may be issued by the external users. Alternatively, the nodes may be specialized to perform only a particular step (or steps) in the processing of a request, or to handle only certain types of requests.

<center>
<img src="./assets/P04L04-004.png" width="650">
</center>

Recall that, in the boss-worker pattern, the workers may be general-purpose (i.e., capable of performing any of the processing) or specialized for particular tasks. Analogously, these architectures can be classified as:
  * **Functionally homogeneous**, when all of the workers are capable of performing any of the processing steps
  * **Functionally heterogeneous**, when particular nodes are specialized to perform particular functions

### **5. Homogeneous Architectures**

<center>
<img src="./assets/P04L04-005.png" width="650">
</center>

In a **functionally homogeneous** architecture, any node can process any type of request and perform any of the actions required in the end-to-end processing of that request. Again, this resembles the basic boss-worker model. The front-end component is the boss, responsible for passing requests to the workers, and each worker can perform all of the steps required to service a request.

The benefit of this approach is that the **front end** can be kept relatively simple. In particular, it need not keep track of which nodes can perform which actions or service which types of requests. The front end can simply pass requests to the next available node in a round-robin manner. Alternatively, a relatively simple enhancement would be for the front end to maintain some information regarding the CPU load (i.e., utilization) on the other nodes in the system and use this information in directing requests to the workers.

***N.B.*** This design does not imply that each node must store all of the data (i.e., state) required by the Internet service. The data may be replicated or distributed across the nodes. However, with a homogeneous design, each node knows how to obtain any information that may be required in executing the service.

One drawback of this approach is that there is little opportunity to take advantage of **caching**. For instance, suppose that a particular node has already serviced a request involving some state. Consequently, it is likely that this state is still present in the node's cache, obviating the need for a remote access to obtain the information. A simple front end that merely passes requests to the nodes in round-robin order cannot exploit this opportunity.

### **6. Heterogeneous Architectures**

<center>
<img src="./assets/P04L04-006.png" width="650">
</center>

In a **functionally heterogeneous** architecture, different nodes are designated to perform particular functions or even to service particular types of requests.

For instance, requests may be divided among the servers based on the *contents* of the requests (e.g., according to the alphabetical ordering of the requested file names). Alternatively, for a service such as eBay, certain servers may be designated to handle browsing requests, whereas others handle buying or bidding requests.

With this design, it is still possible to maintain all of the data in a distributed, shared file system accessible to all of the nodes. However, if particular functions are designated to execute only on a subset of the nodes, it may no longer be necessary to make all of the state available to all of the nodes in the system. Consequently, there are some opportunities for optimization in this respect.

One benefit of this approach is that, given the specialization of each node with respect to the tasks that it performs or the state that it serves, the node is more likely to benefit from **locality** and **caching**.

There are several corresponding trade-offs. First, the **front end** is now more complex, since it must parse a sufficient portion of each incoming request to determine to which of the underlying nodes the request should be passed.

Second, the overall **management** of the system becomes more complex. For instance, if nodes fail, or if the request rate increases and more machines must be added, it is necessary to determine what kinds of machines to add, how to configure them, and which types of requests or tasks to designate for these machines.

Even a change in the workload pattern (e.g., a sudden increase in the number of requests of a particular type) may necessitate reconfiguration. The excess requests cannot simply be redirected to other nodes if those nodes are incapable of performing the corresponding actions or serving the requisite data. This may be the case even if the other nodes are otherwise *idle*.

Consequently, it is considerably easier in these environments to encounter situations in which certain nodes become **hot spots**, with long backlogs of requests pending at those nodes.

## 7. Homogeneous Design Quiz and Answers

Consider a **toy shop** where every worker knows how to build any toy (**homogeneous architecture**). If the rate of arriving orders begins to increase, the homogeneous architecture is kept balanced by:
  * Adding more workers (processes), more workbenches (servers), more tools and parts (storage), etc.
    * The bottom line is that the management is fairly simple (however, it still takes time to achieve this).

## 8. Heterogeneous Design Quiz and Answers

Consider a **toy shop** where every worker knows how to build a specific toy (**heterogeneous architecture**). If the rate of arriving orders begins to increase, the heterogeneous architecture is kept balanced by:
  * Profiling what kinds of toys are in demand and what kinds of resources and expertise those toys require, as well as adding more of the appropriate types of workers, workbenches, and parts accordingly.
    * The bottom line is that management of these systems is much more complex compared to the requirements of a comparable homogeneous architecture.

***Reference***: Brewer "*Lessons from Giant-Scale Services*" (2001).
  * This is a popular reference which discusses the design space of such large-scale Internet services, which also discusses some of the trade-offs associated with choices for data replication vs. partitioning, as discussed previously (cf. P4L2 and P4L3).

## 9. Scale Out Limitations Quiz and Answers

Consider a **toy shop** where every worker knows how to build any toy (**homogeneous architecture**). As the rate of arriving orders begins to increase, the toy shop manager proceeds to **scale out** (i.e., adding workers, workbenches, parts, etc.). This will work until the toy shop manager...
  * Can no longer manage all of the resources
  * Can no longer physically fit more parts and staff in the toy shop
  * Cannot find shops to outsource to (i.e., the toy shop only trusts its own workers)

***N.B.*** These types of limits similarly exist in the context of Internet services as well, e.g.,:
  * There may be a limit to the physical size of the datacenter relative to the amount of resources that can be placed there.
  * Given the complexity of the management processes, there may be limits as to how many different things can be effectively managed.
  * The ability to run custom software stacks (e.g., operating systems, software services, etc.) may be limited.
  * etc.

Therefore, in order to address these challenges, **cloud computing** has emerged as a solution to address some of these limitations regarding the scale which can be supported with existing Internet services solutions.

## 10. Cloud Computing Poster Child: Animoto

<center>
<img src="./assets/P04L04-007.png" width="650">
</center>

Before discussing cloud computing in greater detail, consider the opportunities it affords in the context of **Animoto**. This example was frequently cited in discussions of cloud computing, particularly in its early years (circa 2008-2009).

By the mid-2000s, **Amazon** was already a dominant online retailer, servicing a large volume of online sales transactions. The vast majority of these transactions occurred during the U.S. holiday shopping season (i.e., between Thanksgiving and Christmas). In order to handle this peak load, Amazon provisioned its hardware resources accordingly, acquiring sufficient servers to service this particular load.

Consequently, for the remainder of the year, many of these resources were idle. Some were used for other tasks within the company (e.g., forecasting and other analytics), but even so, there were still a considerable number of idle cycles.

Amazon had already developed the software infrastructure needed to reprovision these machines for use by other services within the company. In 2006, Amazon made these same types of APIs available to the rest of the world. This permitted third parties (i.e., customers outside of Amazon) to execute their workloads on Amazon's hardware, for a fee.

This was the origin of **Amazon Web Services (AWS)** and Amazon's **Elastic Compute Cloud (EC2)**.

<center>
<img src="./assets/P04L04-008.png" width="650">
</center>

One of the companies that appeared around the same time as Amazon's EC2 was **Animoto**, which provides a service that converts an album of photographs into a video. Although seemingly simple, this is a fairly compute-intensive task, involving considerable image processing to make the resulting video appear as smooth as possible.

Animoto elected to concentrate its resources on developing the mechanisms for producing better videos. In lieu of purchasing and operating its own equipment, the company rented some of the computing infrastructure provided over the web as part of Amazon's compute cloud.

Initially, Animoto had a relatively steady workload requiring approximately `50` of Amazon's **compute instances**. These instances were virtual machines. Animoto had no control over precisely how Amazon executed these VMs (e.g., whether they resided on the same physical server or were distributed across many physical servers).

In April 2008, Animoto became available on the Facebook platform. Consequently, with the click of a button, Facebook users could convert their timeline photos or albums into a video. The service subsequently went viral, with `750,000` new users signing up for Animoto within three days.

Consider the corresponding increase in the number of EC2 instances required by Animoto, as shown in the figure above.
  * Monday - `50`
  * Tuesday - `400`
  * Wednesday - `500`
  * Friday - `3,400`

Thus, the resource requirements increased by approximately an order of magnitude in a day, and by nearly two orders of magnitude within the span of four or five days.

It would have been infeasible for Animoto to respond to such a dramatic increase in demand had it pursued the traditional approach of owning and managing its own infrastructure. Even assuming that there was sufficient physical space in the machine room to accommodate all of these machines and sufficient power to operate them, it would have been impossible to bring in, install, wire, configure, etc., so many machines in such a short period of time. Animoto was able to do so by deploying its service in the cloud and taking advantage of the capabilities afforded by cloud computing.

## 11. Cloud Computing Requirements

<center>
<img src="./assets/P04L04-009.png" width="650">
</center>

Consider more formally what cloud computing provides. Traditionally, businesses would purchase and configure the resources needed to support their services. How many resources should be purchased and configured (i.e., what should the **capacity** of these resources be)?

Typically, this decision would be based on some expectation regarding the demand for the particular service, taking into consideration the expected *peak* demand. For instance, given the demand indicated by the red curve in the figure shown above, a business would provision its resources according to the blue line, so as to accommodate the anticipated peak in demand.

However, if these expectations prove inaccurate and demand exceeds the provisioned capacity, requests must be dropped, resulting in **lost opportunity**. In the case of Animoto, given the rapid spike in the workload, this lost opportunity would have been tremendous.

<center>
<img src="./assets/P04L04-010.png" width="650">
</center>

Ideally, the available resources (i.e., capacity) should scale **elastically** with demand, and this scaling should be *instantaneous*. As soon as demand increases, capacity should increase correspondingly. Conversely, as soon as demand decreases, capacity should also decrease. Consequently, the cost of operating these resources to support the service would be proportional to the demand (i.e., to the opportunity for revenue).

Furthermore, all of this should happen automatically, without requiring any particular ingenuity on the part of the user, and the resources should be accessible at any time, from anywhere.

One potential compromise is that the user may not actually *own* these resources that appear on demand. However, this may be an acceptable compromise provided that the aforementioned benefits are realized and that there are appropriate assurances regarding what can potentially go wrong with the resources being accessed.

<center>
<img src="./assets/P04L04-011.png" width="650">
</center>

The goal of **cloud computing** is to provide capabilities approximating this ideal scenario as closely as possible. The resulting requirements can be summarized as follows:
  * **On-demand, elastic resources and services**
  * **Fine-grained pricing** based on usage (as opposed to paying for potentially idle physical servers, as in the hosting datacenters that were the alternative at the time)
  * **Professionally managed and hosted** resources
  * **API-based access**, permitting the resources to be accessed remotely

## 12. Cloud Computing Overview

<center>
<img src="./assets/P04L04-012.png" width="650">
</center>

Given the preceding requirements, consider what is provided via **cloud computing**.

First, there is a pool of **shared resources**. These may take the form of infrastructure (i.e., computation, storage, and networking). This does not imply that a cloud provider such as Amazon rents out physical machines or physical disks. For instance, the provider may rent out virtual machines, potentially interconnected to form virtual clusters, along with the ability to store some amount of state in the underlying storage.

Alternatively, the shared resources may take the form of higher-level **software services** (e.g., email, databases, or processing run-times). From the perspective of a customer, it may be more convenient to rent the infrastructure together with an appropriately configured software stack than to rent the infrastructure alone and subsequently have to deploy, configure, and manage the service. Both of these are options with respect to the types of resources provided via cloud computing.

The infrastructure and software resources are made available via **APIs** for access and configuration. In particular, it must be possible to access and manipulate these resources remotely over the Internet. Typically, this includes web-based APIs, APIs wrapped in libraries that can be integrated into popular language run-times (e.g., Java), command-line interfaces, and other tools.

Providers offer a variety of **billing and accounting** services. In fact, there is an entire marketplace surrounding these services and resources, including pricing models based on spot prices, reservations for future prices, etc.

One common characteristic is that billing is typically not based on *exact* usage, given the high overheads associated with extremely fine-grained monitoring and management. Instead, billing is based on some discrete step function. For instance, compute resources may be offered in a number of preconfigured alternatives (e.g., tiny, medium, large, and extra large), each with a different cost. The user selects the alternative that most closely matches the user's needs and pays the corresponding rate when using the VM.

Finally, all of this is managed by the cloud provider via a sophisticated **software stack**. Common examples include the open-source OpenStack and VMware's vSphere.

## 13. Why Does Cloud Computing Work?

<center>
<img src="./assets/P04L04-013.png" width="650">
</center>

There are two basic principles underlying the cloud computing approach.

The first is the **law of large numbers**. When considering a large number of customers whose resource requirements vary over time, the average across all of these customers tends to be relatively constant. Consequently, given a particular capacity, a cloud provider can service many customers whose respective peaks in demand are shifted in time.

The second is the principle of **economies of scale** (i.e., things are "cheaper by the dozen"). Consider how many different customers a cloud provider can service using a single physical hardware resource. The cost of that resource is amortized over these customers, and is offset by the fees collected from all of them.

## 14. Cloud Computing Vision

<center>
<img src="./assets/P04L04-014.png" width="650">
</center>

Although cloud computing is a relatively recent trend, the *vision* of cloud computing has existed for quite some time. The following description by John McCarthy in 1961 predates the technology by nearly half a century.

> "If computers of the kind I have advocated become the computers of the future, then computing may someday be organized as a public utility, just as the telephone system is a public utility ... The computer utility could become the basis of a new and important industry."

Consider the vision of **computing as a utility**. For instance, when more electricity is needed, one simply turns on a switch, without concern for where the electricity actually comes from. Similarly, the intent of cloud computing is to make computing resources a **fungible utility**, whereby the user need not be concerned with which particular CPUs or disks are ultimately used, or where they are located.

Virtualization is certainly one of the technologies enabling this process. However, there are still several limitations to realizing this vision of computing as a seamless utility.
  * **Hardware dependence** - Even with virtualization, certain hardware dependencies cannot be masked. If the software expects a particular type of hardware platform on which to execute, it cannot simply be executed on another type of resource.
  * **API lock-in** - In using a particular cloud provider, one is expected to continue using that provider's APIs. There is no uniform standard across providers.
  * **Privacy and security** - In the electricity example, the resource is simply brought *in*. With cloud computing, data and potentially even core business services are placed *out* in the cloud. Consequently, privacy and security concerns become considerably more important.
  * **Latency** - There is an actual geographic distance involved in accessing the resources.

## 15. Cloud Computing Definitions Quiz and Answers

The following is a short excerpt from the documents of the National Institute of Standards and Technology (NIST) dated Oct 25, 2011 giving a definition of **cloud computing**:

> "*Cloud computing is a model for enabling **ubiquitous**, convenient, **on-demand network access** to a **shared pool** of configurable computing resources (e.g., network, servers, etc.) that can be **rapidly provisioned** and released with **minimal management** effort or service provider interactions.*"

Match the ***bolded*** phrases with the following categories based on the cloud computing requirement they best describe. (Leave blank if `none`.)
  * elastic resources
    * `on-demand network access`, `shared pool of resources`, `rapidly provisioned`
  * fine-grained pricing
    * (`none`)
  * professionally managed
    * `minimal management`
  * API-based
    * `ubiquitous`

## 16. Cloud Deployment Models

<center>
<img src="./assets/P04L04-015.png" width="650">
</center>

In addition to adopting a definition of cloud computing in 2011, the National Institute of Standards and Technology (NIST) defined several different types of clouds. The first dimension along which clouds are classified is the **deployment model**.

An example of a **public cloud** is Amazon's EC2. In this case, the infrastructure belongs to the cloud provider. However, third-party customers (or *tenants*), essentially anyone with a credit card, can deploy their services and infrastructure on top of Amazon's hardware.

Clouds can also be **private**. Recall that the technology that Amazon made available externally as Amazon Web Services was originally used internally to enable elastic, dynamic provisioning of the physical infrastructure among the various applications and services executed within Amazon. In a private cloud, both the infrastructure and the tenants (i.e., the services and applications executing on top of that infrastructure) belong to the same entity. Cloud computing technology is used internally to provide applications with the aforementioned provisioning capabilities and elasticity.

Another possible deployment model is a **hybrid cloud**. In this case, a private cloud interfaces with a public cloud. The public resources can be used for failover, for additional redundancy, or for dealing with spikes in demand. For instance, the instructor describes companies that use public cloud resources to execute simulated workloads, thereby generating the anticipated request patterns against their privately operated core services for testing purposes.

Finally, the definition also identifies a **community cloud**. This is essentially a public cloud in which the third-party customers using the services or information provided by the cloud are restricted to a particular type of user.

## 17. Cloud Service Models

<center>
<img src="./assets/P04L04-016.png" width="650">
</center>

A second dimension along which clouds are commonly differentiated is the **service model**. The figure shown above illustrates the differences among these models in terms of the division of management responsibilities.

Consider first the case in which an application is executed **on premises**, without the use of cloud computing. In this case, the user is responsible for managing each of the layers shown above. This includes the applications, the data, the run-time, the middleware, the operating system, and the virtualization technology, as well as all of the underlying hardware components (i.e., servers, storage, and networking).

At the opposite extreme, the cloud service can provide the user directly with an **application**. This model is referred to as **Software as a Service (SaaS)**.

For instance, consider the service provided by Gmail. In order to provide email to its employees, a company would ordinarily have to operate a mail server, establish quotas, manage security patches, etc. Alternatively, the company can simply have its employees use Gmail, contracting with Google to provide the company's email service.

In this case, Google manages all of the layers shown in the figure. Google provides the hardware and the system software stack, manages the data, and runs and configures the application, performing the requisite updates, upgrades, etc.

A second model is one in which the cloud service provides a set of APIs that can be used to develop particular types of applications. In this case, the cloud provides a **development or execution environment**, including the operating system and the various libraries and tools needed by the applications executing in that environment. This model is referred to as **Platform as a Service (PaaS)**.

One example is Google App Engine, which the lecture discusses in the context of providing the environment needed to develop applications (e.g., for Android platforms). Similarly, Windows Azure was originally intended purely as a PaaS offering for developing and executing .NET applications. Subsequently, additional types of services were incorporated into the Windows Azure portfolio.

Finally, at the lowest level, clouds can provide **infrastructure instances**. These include compute instances consisting of CPUs (more specifically, *virtual* CPUs) and the accompanying memory, storage, or the network resources needed to form a cluster of such compute instances. Amazon's Elastic Compute Cloud is an example of this **Infrastructure as a Service (IaaS)** model. Other types of hardware resources can also be provided in this manner (e.g., instances with GPUs can be rented from Amazon).

***N.B.*** Recall that in this latter model, the resources made available to the user are *virtualized*. Although it is possible that a tenant may have exclusive use of some subset of the underlying physical resources, it is quite likely that these resources are shared with other tenants.

An exception discussed in the lecture is that of certain high-performance instances provided by Amazon. For instance, in renting a virtual cluster of such instances, the individual VMs actually execute independently on physical hardware. Similarly, in the GPU-enabled instances described here, the GPUs are not shared. This is due to the technical difficulties associated with achieving sufficient performance in a virtualized environment for these particular types of instances.

## 18. Requirements for the Cloud

<center>
<img src="./assets/P04L04-017.png" width="650">
</center>

Given the preceding discussion, the technologies used to support cloud computing offerings must address a number of **requirements**.

  1. **Fungible resources** - It must be possible to readily repurpose resources to support different customers, potentially with different requirements. If a provider had to allocate and maintain physical resources for each individual customer, matching precisely the physical resources that each customer believed necessary, the economic opportunity for cloud computing would be lost. Furthermore, fungibility is needed to deal with the heterogeneity of the resources within the cloud. For instance, there may be different generations or even different types of servers, and it is undesirable to expose this degree of heterogeneity to the users.
  2. **Elastic, dynamic resource allocation** - The resource management mechanisms must support the basic premise of cloud computing, i.e., the ability to flexibly and dynamically adjust the resources allocated to cloud users according to their needs.
  3. **Scale** - These management mechanisms must operate at the scale of thousands or tens of thousands of nodes. Scale is important both from the perspective of the provider (i.e., how many resources it must manage) and from that of the customer. Customers often turn to the cloud precisely because they would otherwise lack access to sufficiently large pools of resources. Consequently, the cloud must also support the allocation of very large collections of resources to an *individual* customer.
  4. **Dealing with failures** - Once scale is introduced, failures become practically inevitable. Given some probability that an individual component will fail, the more such components that are assembled into a system, the greater the probability that something in that collection will fail. Consequently, mechanisms for dealing with failures must be incorporated into the system.
  5. **Multi-tenancy** - By definition, cloud resources are shared among multiple tenants. The cloud management mechanisms must provide performance guarantees and isolation among the various workloads and tenants. For instance, it must not be possible for one misbehaving tenant to take control of all of the resources, thereby adversely affecting the performance of the remaining tenants.
  6. **Security** - An additional consideration is the isolation of the state accessed in the cloud. The cloud must provide guarantees regarding the privacy of the tenants' data and the security of the execution environment. These guarantees must apply both among tenants and between the tenants and the cloud provider. For instance, the provider should not be able to access or otherwise take advantage of the state managed by an individual tenant. Conversely, the cloud platform itself must be protected from vulnerabilities present within an individual tenant, so that one tenant cannot adversely affect the entire platform.

## 19. Cloud Failure Probability Quiz and Answers

Consider now why failures are a prominent issue in large-scale systems (e.g., cloud platforms) compared to systems for which scale is of less concern.

A hypothetical cloud has `n = 10` components (CPUs). Each has a failure probability of `p = 0.03`.

What is the probability that there will be a **failure** somewhere in the system?
  * `26%`
    * `1 - (1 - p)`<sup>`n`</sup>` = 0.26` (where `n = 10`)

What if the system has `n = 100` components?
  * `95%`
    * `1 - (1 - p)`<sup>`n`</sup>` = 0.26` (where `n = 100`)

***N.B.*** Modern cloud systems have `n` components on the order of `10`<sup>`3`</sup>, `10`<sup>`5`</sup>, or even more. Even though they typically operate at a much lower `p` level than `0.03`, in general as more components are added to the system, the probability of failure increases dramatically. Therefore, it is necessary to include mechanisms that are prepared to deal with these types of failures (e.g., software timeouts, restart/retry, backups, checkpointing, etc.).

***Reference Equations***:
* Probability of a *single* component *NOT* failing
```
(1-p)
```
* Probability of *none* of the components failing
```
(1-p)^n
```
* System failure probability
```
1 - [(1-p)^n] (and * 100 for % value)
```

where:
* `p` is the failure probability of a *single* component
* `n` is the number of components

## 20. Cloud-Enabling Technologies

<center>
<img src="./assets/P04L04-018.png" width="650">
</center>

Given the requirements outlined previously, consider some of the technologies involved in enabling cloud computing.

Recall the need for **virtualization** in providing fungible resources that can be dynamically repurposed with respect to which applications they serve and how they are used. In particular, it need not be the case that the provider has precisely the CPU or type of device expected by a particular customer.

Additionally, technologies are needed to support the dynamic **provisioning and scheduling** of the infrastructure resources. Examples of platforms serving this purpose include Mesos and Hadoop's YARN.

To accommodate customers' requirements with respect to scale, cloud technologies must provide the ability to **process and store large amounts of data**. There are a number of big data processing frameworks available for this purpose (e.g., Hadoop MapReduce and Spark).

With respect to the data storage layer, cloud computing platforms incorporate **distributed file systems**. These file systems typically operate in an *append-only* manner, as opposed to supporting arbitrary rewriting, deletion, and modification of the data. Other technologies facilitating the storage, access, and manipulation of data at scale include:
  * **NoSQL** technologies, which depart from the traditional relational SQL database model
  * **Distributed in-memory caches**, permitting data to be stored across the memories of multiple machines, thereby avoiding repeated disk accesses

In addition to receiving the appropriate amount of resources, cloud computing customers must be isolated from one another so that each has the impression of owning its allotment of resources. Consequently, mechanisms are needed for providing **software-defined** portions of the underlying resources. For instance, a customer can be provided with its own software-defined datacenter, or with a subset of the storage or network resources defined and controlled via software.

Finally, particularly given the complexity of these environments, cloud computing platforms must incorporate efficient **monitoring** technologies. For instance, processing logs in real time permits the detection of anomalies or failures. This functionality can also be provided as a service to users who, in addition to batch access to potentially large amounts of data, may require real-time or even interactive access to the information produced by their applications.

Examples of technologies providing monitoring and real-time log processing functionality include Flume (open source), CloudWatch (an Amazon service), and Log Insight (part of VMware's portfolio).

## 21. The Cloud as a Big Data Engine

<center>
<img src="./assets/P04L04-019.png" width="650">
</center>

One benefit of cloud computing is that it affords practically anyone access to a seemingly unlimited amount of resources. Provided that one can pay for them, it is possible to obtain the resources needed to work on difficult problems involving considerable amounts of data and processing.

To give some indication of the amount of data involved, consider the illustrations shown above. In 2011 alone, **`1.8 zettabytes (ZB)`** of data were created. This is equivalent to:
  * Every person in the U.S. tweeting `4,320` times per day
  * `200 billion` high-definition movies, each approximately two hours in length (i.e., it would take approximately `47 million years` to watch all of these movies)

<center>
<img src="./assets/P04L04-020.png" width="650">
</center>

Alternatively, consider the storage required for this amount of data. It would take `57.5 billion` of Apple's `32 GB` iPads to store `1.8 ZB` of data. Stacked together, these would reach a height `25` times that of Mt. Fuji, as illustrated above. Recall that this represents the data generated in 2011 alone.

Clearly, an individual application need not access all of the data generated worldwide. However, many applications (e.g., for scientific discovery, improving social services, etc.) do require access to considerable amounts of data.

In considering the **cloud as a big data engine**, there are several layers necessary to provide the infrastructure and services needed by these applications. At a minimum, a cloud platform providing a PaaS stack for big data processing must incorporate:
  * A **data storage layer** permitting data to be stored and accessed across a large number of nodes
  * A **data processing layer** permitting applications to be expressed in a parallel manner (ideally, with ease), so that the data can be processed across potentially many nodes

Recall that accessing memory, particularly local memory, is faster than accessing disk, especially if the disk is attached to another node. Consequently, most of these stacks also incorporate a **caching layer**, whereby data can be brought into memory, potentially distributed across the memories of multiple nodes in the system.

Although a big data platform must incorporate a processing framework, consider how smaller amounts of data are commonly analyzed (e.g., via SQL queries or some other querying mechanism). Accordingly, big data stacks often incorporate **language front ends** to facilitate expressing these data processing operations.

A common use of large amounts of data is to analyze the data in search of particular patterns. Such data mining operations often involve common functions (e.g., certain machine learning algorithms). Consequently, just as it is common to support popular language front ends, it is also common to support popular **analytics libraries**.

Finally, much of the data of interest is generated continuously, as opposed to being generated once and constituting a complete data set at that point. Furthermore, the results of analyzing this information may themselves be derived continuously and updated over time. Consequently, a common service to incorporate into a big data cloud is support for **streaming**, both for inputs and for outputs.

## 22. Example Big Data Stacks

<center>
<img src="./assets/P04L04-021.png" width="650">
</center>

Having discussed a number of individual technologies and the types of functionality required of cloud computing platforms, consider now a high-level overview of two popular open-source big data stacks used on these platforms:
  * The **Hadoop** big data stack
  * The **Berkeley Data Analytics Stack (BDAS)**

There are numerous other alternatives, both proprietary and open source. For instance, the HPCC stack developed by LexisNexis actually predates Hadoop, although it was not as widely used outside of the LexisNexis environment. In terms of popularity and adoption in both commercial and academic/research settings, the two stacks shown above were among the dominant ones at the time of the lecture.

<center>
<img src="./assets/P04L04-022.png" width="650">
</center>

Consider first the **Hadoop** architecture. At the bottom of the stack is the data storage layer, the **Hadoop Distributed File System (HDFS)**. Given large amounts of data, HDFS is responsible for partitioning and replicating the data, ensuring that data is not lost, avoiding hot spots in the system, etc.

Above this is a processing framework that permits computation on the data and deals with scheduling particular data manipulation operations on specific nodes. Ideally, this scheduling should be performed in such a manner that it is unnecessary to continually move data from one node to another depending on which task needs to process it. The intent here is simply to illustrate the breadth of technologies in this space, so the details of the **MapReduce** framework will not be discussed further.

**HBase** provides a table-like view of the stored data, similar to that familiar from the context of databases, although distinct from the relational representation of data used in an SQL environment.

To support data processing and querying operations such as those supported by SQL databases, the **Hive** language front end translates an SQL query into a number of MapReduce operations. In the example described in the lecture, these operations in turn operate on data stored in HBase tables on top of the distributed file system.

There are a number of additional higher-level services. For instance, end users can use the **R** environment to describe how data should be processed and analyzed, or use one of the collection of machine learning algorithms supported by the **Mahout** component of the Hadoop stack. Other technologies provide more specialized functionality or different interfaces to the end users.

At the lowest level, all of these ultimately result in a number of more primitive operations that can execute on top of the distributed file system where the data resides. Additionally, various supporting services are needed for locking or coordination (e.g., ZooKeeper), or for streaming data into the distributed environment (e.g., Flume).

<center>
<img src="./assets/P04L04-023.png" width="650">
</center>

Consider now the **Berkeley Data Analytics Stack (BDAS)**. Similarly, there is a data storage layer (HDFS), and additionally an in-memory file system (**Tachyon**) for maintaining data in memory.

It is possible to execute the regular Hadoop MapReduce engines on top of this layer, or to use another programming model/processing framework, **Spark**. There are a number of front ends for Spark corresponding to the different types of processing to be performed on top of this framework (e.g., SQL queries, stream processing, graph processing, and machine learning operations).

Another important component is **Mesos**, the lowest-level scheduling framework (i.e., resource manager). Mesos permits the resources to be partitioned for use by different types of frameworks. For instance, there may be a Hadoop partition, a Spark partition, and an MPI partition. Via this stack, the frameworks can coordinate and negotiate among themselves, thereby permitting elasticity across these very different types of frameworks.

## 23. Lesson Summary

This lecture discussed several technologies pertinent to **datacenters**. In particular, it described commonly used multi-tier software architectures and the management trade-offs associated with these architectures.

Additionally, the lecture discussed **cloud computing** and its role in addressing some of the challenges associated with the scale and cost of supporting very large applications and services. Finally, the lecture briefly surveyed some of the popular technologies comprising the cloud computing landscape.
