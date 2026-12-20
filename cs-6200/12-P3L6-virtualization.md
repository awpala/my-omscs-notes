# P3L6: Virtualization

## 1. Preview

This lecture discusses **system virtualization**, and in particular the role of the virtualization layer as a component of the system software stack involved in managing the underlying physical resources.

After considering what virtualization is and why it is useful, the lecture will examine the technical approaches used in several popular virtualization solutions (e.g., Xen, KVM, and VMware ESX). Finally, the lecture will discuss some of the changes made to the underlying hardware in response to the increased use of virtualization, specifically in the context of the x86 architecture.

***Reference***: Rosenblum and Garfinkel, "*Virtual Machine Monitors: Current Technology and Future Trends*" (2005). Much of the discussion in this lecture is based on this paper. Given the date of publication, a number of developments in virtualization have occurred subsequent to those described in the paper.

## 2. What Is Virtualization?

<center>
<img src="./assets/P03L06-001.png" width="650">
</center>

The idea of **virtualization** dates back to the 1960s at IBM. At that time, it was customary to have relatively few, large mainframe computers, shared among a number of users and used to provide a variety of business services.

Consider what would be required in order to *concurrently* execute all of these different workloads on the same physical machine. In particular, it would be quite restrictive to require that there be a single operating system capable of supporting all of the applications that any of these users might wish to execute. Consequently, it was desirable to have a model whereby **multiple operating systems** could be deployed concurrently on the *same* hardware platform.

With virtualization, each of the operating systems depicted in the figure shown above has the illusion that it owns the underlying hardware resources. The amount of a particular resource visible to an operating system may be smaller than that available on the physical machine (e.g., the operating system may think that it owns a machine with considerably less memory).

An operating system, together with the applications executing on that operating system and the virtual resources available to it, constitutes a **virtual machine (VM)**. This distinguishes it from a physical machine on which the corresponding software stack executes natively. Virtual machines are also referred to as *guests*, *guest VMs*, *domains*, or *guest domains*.

In order for these virtual machines to coexist on a physical machine, there must be some underlying functionality responsible for allocating and managing the *actual* hardware resources. Furthermore, it is necessary to provide some guarantees regarding the isolation of the virtual machines from one another. These are the responsibilities of the **virtualization layer**, also referred to as the **virtual machine monitor (VMM)** or **hypervisor**.

## 3. Defining Virtualization

<center>
<img src="./assets/P03L06-002.png" width="650">
</center>

A more formal characterization of virtualization is provided by Popek and Goldberg (1974), who describe a **virtual machine** as an "*efficient, isolated duplicate of the real machine*." Consider what each of the qualifications in this definition implies for the software that makes it possible for such a machine to exist (i.e., the **virtual machine monitor**).

  1. **Fidelity** - The VMM must provide an environment for programs that is essentially identical to that provided by the original machine. For instance, consider the type of CPU on which the operating system thinks it is executing, the types of devices that it sees, etc. Although the *capacity* of a resource may differ, the representation of the hardware visible to the guest should correspond to that of the underlying platform.
  2. **Performance** - Programs executing in this environment should experience, at worst, a minor decrease in execution speed. For instance, a program executing on a VM with two CPUs may take considerably longer to complete than when executing natively on a machine with four CPUs. Clearly, some of this difference is attributable to the amount of resources available to the program. The goal is that, given the *same* amount of resources, the operating system and its applications should execute at speeds as close as possible to those achieved natively.
  3. **Safety and isolation** - The VMM must retain complete control of the system resources. In particular, it must be the VMM that determines which virtual machine is permitted to access which resources, so that it can enforce isolation among the virtual machines.

***N.B.*** The last requirement does not imply that the VMM must inspect *every single access* to a hardware resource. The VMM may determine that a particular VM can safely access a resource directly. However, once the VMM has made this determination and put the appropriate controls in place, the VM itself must be unable to change this policy in a manner that could adversely affect the other VMs residing on the machine.

Reference: Popek and Goldberg "*Formal Requirements for Virtualizable Third Generation Architectures*" (1974)

## 4. Virtualization Technologies Quiz and Answers

Based on the classical definition of **virtualization** by Popek and Goldberg (1974), which of the following can be considered **virtualization technologies**? (Select all that apply.)
  * VirtualBox
    * `APPLIES`
  * Java Virtual Machine (JVM0)
    * `DOES NOT APPLY`
  * Virtual GameBoy
    * `DOES NOT APPLY`

**Explanation**: The ***goals*** of the system or platform virtualization are different than those intended by the Java Virtual Machine (JVM) or a hardware emulator (e.g., Virtual GameBoy). Per the definition given by Popek and Goldberg, a virtual machine is an efficient, isolated duplicate of the real machine. JVM is a language run-time which provides system services and portability for Java applications, which is very different from the underlying physical machine. Simulator, hardware emulators (e.g., Virtual GameBoy) emulate the hardware platform in question (e.g., GameBoy), which similarly is different from the underlying hardware platform on which the emulator runs. Therefore, with system virtualization (e.g., VirtualBox), the physical hardware that is visible to the virtual machine is ***identical*** (or at least very similar) to the underlying physical platform itself which supports the execution of the virtual machine.
  * ***N.B.*** Classical definition of **virtualization** (cf. Popek & Goldberg, 1974): **Virtualization** (or a **virtual machine**) is an efficient, isolated duplicate of the machine.

***Examples References***:
  * [VirtualBox](https://www.virtualbox.org/manual/ch01.html)
  * [Java Virtual Machine (JVM)](http://en.wikipedia.org/wiki/Java_virtual_machine)
  * [Virtual GameBoy](http://fms.komkon.org/VGB/)

## 5. Benefits of Virtualization

<center>
<img src="./assets/P03L06-003.png" width="650">
</center>

One of the principal benefits of virtualization is **consolidation**, i.e., the ability to execute multiple virtual machines, each with its own operating system and applications, on a single physical platform.

Consider the cost of supporting a given workload if it is possible to do so with fewer physical machines. In addition to the cost of the machines themselves, less physical space is required to house them, fewer administrators may be needed to manage them, and the cost of electricity to operate them may be reduced. Consequently, consolidation can both **decrease costs** and **improve manageability**.

Furthermore, once an operating system and its applications are encapsulated in a VM, they are effectively decoupled from the particular physical machine on which they happen to be executing. It is therefore possible to **migrate** the entire software stack to another machine, or even to **clone** it onto several machines at the same time. Consider the utility of these mechanisms with respect to:
  * **Availability** - Given an increase in load on a service, additional instances of the VM providing that service can be created to accommodate the increased demand.
  * **Reliability** - Suppose it is detected that a particular node is becoming excessively hot and is likely to fail. The VMs executing on that node can be migrated to other physical nodes prior to the failure.

There are several additional benefits to encapsulating the operating system and its applications in this manner.
  * **Security** - The effects of a bug or of malicious behavior can be confined to the resources available to the particular VM in which the offending software executes.
  * **Debugging** - Virtualization has proved particularly useful in operating systems research. A researcher can introduce a new feature into the operating system executing in a VM, observe its effects, and debug it. Consider the time involved in repeatedly performing the corresponding experiment on native hardware, particularly if each iteration involves restarting the machine and subsequently searching through the log and error files to determine what went wrong.
  * **Support for legacy operating systems** - A particular application may require an older operating system. It would be expensive to dedicate an entire physical machine to that operating system simply to continue running this application. The legacy operating system and application can instead be packaged together in a VM and consolidated with other VMs on the same hardware.

## 6. Benefits of Virtualization Quiz 1 and Answers

If **virtualization** has been around since the 1960s, why has it not been used ubiquitously until relatively recently? (Select all that apply.)
  * Virtualization was not efficient
    * `DOES NOT APPLY`
  * Everyone used Microsoft Windows
    * `DOES NOT APPLY`
  * Mainframes were not ubiquitous
    * `APPLIES`
  * Other hardware was cheap
    * `APPLIES`

**Explanation**: The majority of companies historically did not necessarily run mainframe computers, but rather they ran servers based mostly on the x86 architecture. This arrangement was more affordable, and it was generally much simpler to add new pieces of hardware than to determine how to make multiple applications and multiple operating systems coexist on that *same* hardware platform. Therefore, this trend of simply buying/adding more machines in order to run a different kind of operating system to support different applications continued for several decades, up until recently.

## 7. Benefits of Virtualization Quiz 2 and Answers

If **virtualization** was not widely adopted in the past, then what changed? Why did we start to care more about virtualization? (Select all that apply.)
  * Servers were under-utilized
    * `APPLIES`
  * Datacenters were becoming too large
    * `APPLIES`
  * Companies had to hire more system administrators
    * `APPLIES`
  * Companies were paying high utility bills to run and cool servers
    * `APPLIES`

**Explanation**: In the process of following the approach of buying new hardware whenever there is a need to run a slightly different operating system or to support slightly different applications (cf. Section 6, Quiz 1), datacenters became too large. Simultaneously, some of the server were being severely under-utilized; in fact, on average, the utilization rates in datacenters were at a maximum of around 10-20%. Consequently, companies--now having to manage these large datacenters containing many machines--required the addition of more personnel (e.g., system administrators) to manage this complexity, as well as had to manage increasing operating costs (e.g., ensuring that the machines operated within a certain allowable temperature variability range). Cumulatively, these factors contributed to companies spending nearly 70% of their information technology (IT) budget on operating expenses (i.e., to the detriment of capital expenditures on new hardware, new software services, etc.). Therefore, it became apparent there was an importance/urgency in revisiting (previously "dormant") virtualization technology as a mechanism for consolidating these workloads onto fewer hardware resources that will be easier to manage and more cost-effective to operate.

## 8-9. Virtualization Models

### **8. Introduction**

<center>
<img src="./assets/P03L06-004.png" width="650">
</center>

Before considering the technical requirements for virtualization, it is useful to distinguish between two commonly used models, based on the position of the virtualization layer relative to the hardware and the operating system.
  * **Bare-metal** (or **hypervisor-based**) virtualization, also referred to as *type 1* virtualization
  * **Hosted** virtualization, also referred to as *type 2* virtualization

### **8. Bare Metal**

<center>
<img src="./assets/P03L06-005.png" width="650">
</center>

The **bare-metal** model corresponds to the organization depicted earlier in this lecture. The **hypervisor** executes directly on the hardware, manages the physical resources of the machine, and supports the execution of entire virtual machines on top of it.

One difficulty with this model becomes apparent upon considering the management of **devices**. Recall from the preceding lecture that, in order for an operating system to manage a particular device, it is necessary to have a corresponding device driver. If the hypervisor is now responsible for managing *all* of the hardware, a device manufacturer would presumably have to provide drivers for each of the hypervisors on which its devices are to be supported, in addition to the drivers already provided for the various operating systems.

To alleviate this problem, a special **privileged VM** (or **service VM**) can be incorporated into the bare-metal model. This VM runs a standard operating system and is given sufficient privileges to manipulate the hardware in much the same manner as if the operating system were running natively. Consequently, the existing device drivers for that operating system can be used to control the corresponding devices.

In addition to running device drivers, the service VM can perform **management** and **configuration** tasks (e.g., specifying how the hypervisor is to apportion the resources of the machine among the guest VMs).

<center>
<img src="./assets/P03L06-006.png" width="650">
</center>

Consider two examples of hypervisor-based virtualization solutions, **Xen** and **VMware ESX**. Observe in particular where the device drivers reside in each of these implementations.

In Xen, the virtual machines are referred to as **domains**. The privileged domain is referred to as **domain 0** (`dom0`), whereas the unprivileged guest domains are referred to as `domU`s. Xen itself is the hypervisor. Management of a device involves the execution of the corresponding driver in `dom0`. Xen is available both as an open-source system and in a version supported by Citrix (XenServer).

In the case of VMware ESX, the device drivers reside in the **hypervisor**. Why is it feasible for VMware to require that vendors provide drivers specifically for its hypervisor?
  * VMware was among the first vendors in this market and, at the time of the lecture, accounted for a large fraction of the virtualized server cores in use.
  * In targeting servers (e.g., machines in datacenters), there are relatively few different devices that must be supported compared with the variety of devices found on client platforms (e.g., laptops and desktops).

VMware also exports APIs for third-party developers and for users to specify the policies to be enforced by the hypervisor. Earlier versions of ESX incorporated a Linux-based control environment for management purposes. In the version discussed in the lecture, configuration tasks are performed via remote APIs.

### **9. Hosted**

<center>
<img src="./assets/P03L06-007.png" width="650">
</center>

In the **hosted** model, the software immediately above the hardware is a full-fledged operating system (i.e., the **host operating system**). As in the case of native execution, it is this operating system that is responsible for managing the underlying physical resources.

The host operating system incorporates a **VMM module** which provides the virtual platform interface to the guest VMs and participates in the scheduling of and context switching among these VMs. Whenever necessary, this module can invoke the device drivers and other components of the host operating system.

The benefit of this organization is that much of the functionality needed to support the execution of virtual machines has already been developed for the host operating system. Consequently, considerably less of this functionality has to be reimplemented in the VMM.

***N.B.*** Observe in the figure shown above that, in addition to the guest VMs supported via the VMM module, it is still possible to execute ordinary applications *directly* on the host operating system.

<center>
<img src="./assets/P03L06-008.png" width="650">
</center>

An example of a hosted virtualization solution is **KVM (Kernel-based Virtual Machine)**. In this case, the host operating system is Linux. Linux continues to manage the physical hardware and to support the execution of regular Linux applications. The additional functionality needed to execute a guest VM is provided via a combination of a kernel module (**KVM**) and a hardware emulator (**QEMU**).

Recall that a goal of virtualization is to present to the guest a platform essentially identical to the underlying hardware. Why, then, is a hardware *emulator* needed? In the configuration described here, QEMU operates in a virtualization mode. For instance, on an Intel or AMD x86 platform, the guest also sees an x86 platform. Much of the execution can proceed directly on the hardware, with intervention required for certain critical operations, for which control can be transferred to the KVM module in the host operating system. For I/O, the support for the actual devices, including the corresponding drivers, is already present in Linux.

A significant benefit of KVM is that it can take advantage of the continual contributions made by the Linux open-source community. For instance, as support for new hardware features and devices, security updates, bug fixes, etc., become available in Linux, these developments can also be leveraged by KVM.

Interestingly, the original intent of the KVM module was to allow ordinary Linux applications to take advantage of virtualization-related hardware features that were beginning to appear on commodity platforms. It was subsequently recognized that the same support could be used to execute an entire guest operating system. Within approximately three months, KVM had been incorporated into the mainstream Linux kernel as a virtualization solution.

## 10. Bare Metal or Hosted Quiz and Answers

Classify the following **virtualization products** as **bare-metal/hypervisor-based** (`HV`) or **host-OS-based** (`OS`):
  * KVM
    * `OS`
      * ***N.B.*** With respect to KVM, the host operating system switches to a mode/module in order to assume a hypervisor-like role, whereby the rest of the operating system provides a secondary supporting role (i.e., akin to a privileged partition).
  * Fusion
    * `OS`
  * VirualBox
    * `OS`
  * VMware Player
    * `OS`
  * VMware ESX
    * `HV`
  * Citrix XenServer
    * `HV`
  * Microsoft Hyper-V
    * `HV`

## 11. Virtualization Requirements Quiz and Answers

In the following options, which are **virtualization requirements**? (Select all that apply.)
  * Present the virtual platform interface to the guest virtual machines
    * `APPLIES` - At the lowest level, the virtual machine monitor (VMM) must provide the guest virtual machines with a virtual platform interface to all of the hardware resources (e.g., the CPU, the memory, the devices, etc.).
  * Provide isolation across the guest virtual machines
    * `APPLIES` - The virtual machine monitor (VMM) must isolate the guest virtual machines from each other. This can be easily achieved by using similar mechanisms to those used by operating systems to provide isolation across the guest virtual machines (e.g., preemption, hardware support via the memory management unit (MMU) to perform fast validations and translations of memory references/addresses, etc.)
  * Protect the guest operating system from applications running in the virtual machine
    * `APPLIES` - Within the virtual machine, at the top-most level of the stack, the virtualization solution must continue to provide the ability to protect the guest operating system from faulty or malicious applications (e.g., it is undesirable for the entire guest operating system to crash if a single application crashes). To achieve this, it is necessary to have separate protection levels both for the applications as well as for the guest operating system (i.e., it is *not* permissible to run the guest operating system and the applications at the *same* protection level). Therefore, these expectations that exist when the guest operating system is executing natively on the physical platform must also be met in the virtualized environment as well.
  * Protect the virtual machine monitor (VMM) from the guest operating system
    * `APPLIES` - The virtualization solution must have mechanisms to protect the virtual machine monitor (VMM) from the guest operating system(s). It is undesirable for a single faulty or malicious guest operating system to bring down the hypervisor for the entire machine. Therefore, it is *not* permissible to have a solution wherein the guest operating system and the virtual machine monitor (VMM) run at the *same* protection level; instead, they must be separated.

## 12. Hardware Protection Levels

<center>
<img src="./assets/P03L06-009.png" width="650">
</center>

In considering how to meet the requirements identified in the preceding quiz, recall that commodity hardware may provide *more than two* levels of protection. For instance, the x86 architecture, particularly prevalent in the server market, provides four protection levels, referred to as **rings**.

In the case of native execution, the operating system resides in **ring `0`**, the most privileged level, at which it has access to the hardware resources and can execute privileged instructions. Applications execute in **ring `3`**, the least privileged level. An attempt by an application to perform an operation for which it lacks sufficient privileges can cause a **trap**, thereby transferring control to the operating system in ring `0`.

<center>
<img src="./assets/P03L06-010.png" width="650">
</center>

Observe that two of the protection levels in the figure shown previously were unused. Consequently, one possibility for introducing a hypervisor is to arrange the software stack as follows:
  * **Ring `0`** - The hypervisor, which must now have ultimate control over the hardware resources
  * **Ring `1`** - The guest operating system, which must have greater privileges than its applications, but fewer privileges than the hypervisor
  * **Ring `3`** - The applications, which can continue to execute at the same protection level as before

<center>
<img src="./assets/P03L06-011.png" width="650">
</center>

More recent x86 architectures provide two additional **modes** of execution, namely **root** and **non-root** mode. Within *each* of these modes there are still four rings of protection.
  * In **root mode**, the hypervisor executes in ring `0`, with full privileges to access the hardware.
  * In **non-root mode**, a guest VM can retain the same arrangement as in the native case, i.e., the guest operating system executes in ring `0` and the applications execute in ring `3`.

How, then, is the hypervisor protected from a guest operating system also executing in ring `0`? Certain operations are restricted in non-root mode, even at this privilege level. An attempt to execute such an operation can cause a **VM exit** (i.e., a transfer of control to the hypervisor in root mode). Upon completing the requisite processing, the hypervisor performs a **VM entry**, thereby returning control to the guest in non-root mode, in this example to the operating system in ring `0`.

## 13. Processor Virtualization

<center>
<img src="./assets/P03L06-012.png" width="650">
</center>

Given the availability of hardware protection levels, consider how to allow a guest to execute on a virtual platform that appears identical to the physical platform, while still achieving near-native execution speeds.

The key observation is that the instructions issued by the guest can, for the most part, be **executed directly by the hardware**. Recall that an operating system does not intervene on every instruction executed by an application, or even on every memory reference made by that application. Similarly, so long as the guest operating system and its applications operate within the resources allocated to them by the hypervisor, there is no need for the hypervisor to intervene. These instructions can therefore execute at hardware speeds.

Consider now what happens when the guest attempts to execute a privileged instruction for which it lacks the requisite privileges.
  1. **Trap** - The processor automatically transfers control to the most privileged protection level, at which the hypervisor executes.
  2. The hypervisor determines what operation the guest attempted to perform and whether that operation should be permitted. If the operation is illegal, the hypervisor can take appropriate action (e.g., terminate the VM).
  3. **Emulate** - If the operation is legal, the hypervisor must ensure that, from the perspective of the guest operating system, the effect is precisely that which the guest would have observed had it executed the instruction on hardware under its own control.

Observe that in order to accomplish the last step, the hypervisor may actually have to execute a somewhat different sequence of operations on the physical machine. It is the *behavior observed by the guest* that must be reproduced. This mechanism, referred to as **trap-and-emulate**, is central to achieving efficient processor virtualization.

## 14. x86 Virtualization in the Past

### **Problems with Trap-and-Emulate**

<center>
<img src="./assets/P03L06-013.png" width="650">
</center>

The trap-and-emulate approach worked quite well for mainframe computers. However, when attempts were made in the 1990s to apply this approach to the increasingly prevalent x86 architecture, a problem arose.

Recall that at that time x86 processors supported four rings of protection, without the additional distinction between root and non-root modes. Consequently, in the organization described previously, the hypervisor would execute in ring `0` and the guest operating system in ring `1`.

On these earlier x86 platforms, there were **`17` problematic instructions** for which execution at a reduced privilege level did not necessarily produce the trap required by the hypervisor. In particular, an attempt to perform a privileged operation could **fail silently**, i.e., the intended change would not take effect, and the processor would proceed with the next instruction without transferring control to the hypervisor.

For instance, consider the manipulation of the interrupt-enable bit in the processor flags register (cf. `PUSHF` and `POPF`). Suppose the guest operating system attempts to disable interrupts before executing a sequence of operations that must not be interrupted. If the attempted change to the flags register fails silently, there are two problems:
  * The **hypervisor** never receives control. Consequently, it has no indication that the guest wished to disable interrupts and has no opportunity to emulate the corresponding behavior.
  * The **guest operating system** has no indication that the attempted change failed. Consequently, it proceeds with the subsequent operations under the assumption that interrupts have been disabled.

An interrupt occurring in the midst of these operations could therefore leave the operating system in an inconsistent state or even result in deadlock. Observe that the very purpose of manipulating the flags register in this example was to prevent such an occurrence.

## 15. Problematic Instructions Quiz and Answers

In earlier x86 platforms, the CPU flag **privileged register** was accessed via the **instructions** `POPF` and `PUSHF` that ***failed silently*** if not called from **ring 0** (**hypervisor**). What do you think can occur as a result? (Select the correct option.)
  * The guest virtual machine could not request interrupts enabled
  * The guest virtual machine could not request interrupts disabled
  * The guest virtual machine could not determine the current state of the interrupts enabled/disabled bit
  * All of the above
    * `CORRECT` - To perform any of the indicated operations indicated in the other options, this requires access to the privileged register and requires execution of the corresponding instructions `POPF` and `PUSHF`. When these fail silently, the guest virtual machine assumes that the request completed, and may consequently interpret some other information that is on the stack incorrectly (i.e., as if it were information provided by the privileged register). Therefore, none of these operations will be performed successfully.

## 16. Binary Translation

<center>
<img src="./assets/P03L06-014.png" width="650">
</center>

One solution to the problem posed by the `17` instructions discussed previously is to **rewrite the binary** of the guest in such a manner that the problematic instructions are never actually issued to the processor. This approach is referred to as **binary translation**.

The work was pioneered at Stanford University by a research group led by Mendel Rosenblum and was subsequently commercialized by VMware. The instructor observes that, over fifteen years later, VMware still accounted for by far the largest share of virtualized cores in the server market. Rosenblum, who served as VMware's chief scientist for approximately ten years before returning to Stanford full-time, was recognized as an ACM Fellow for his role in "*reinventing virtualization*."

<center>
<img src="./assets/P03L06-015.png" width="650">
</center>

A key objective for VMware was to support the execution of **unmodified guest operating systems**. Consider, for instance, the likelihood that a startup could persuade Microsoft to modify Windows in order to make the startup's virtualization solution successful. Ideally, it should be possible to install the guest operating system without having to change its implementation, install special drivers, etc. This is referred to as **full virtualization**.

How can this objective be reconciled with the need to rewrite portions of the guest binary? The translation is performed **dynamically**, as the guest executes, as follows:
  1. Capture a sequence of instructions that is about to execute, at some meaningful granularity (e.g., a basic block, loop, or function). The precise sequence to be executed may depend on input parameters available only at run time. Consequently, determining all such sequences statically, prior to execution, may be inefficient or even infeasible.
  2. Inspect the block for occurrences of the problematic instructions. If none are encountered, the block can be marked as safe and executed directly on the hardware.
  3. If a problematic instruction is encountered, translate it into a sequence of instructions that avoids issuing the offending instruction while emulating its intended behavior. In some cases, it is possible to accomplish this without even incurring a trap to the hypervisor.

Clearly, capturing, inspecting, and potentially translating code introduces additional overhead. One optimization is to **cache** the translated code fragments corresponding to the basic blocks so that subsequent executions can reuse the translation. Another is to distinguish between application and kernel code so as to restrict the analysis to the portions of the binary for which it is necessary (e.g., the kernel code).

## 17. Paravirtualization

<center>
<img src="./assets/P03L06-016.png" width="650">
</center>

Suppose now that the primary objective is to achieve good performance without incurring the overhead and complexity associated with supporting an unmodified guest. What can be done if it is permissible to **modify the guest operating system**?

With **paravirtualization**, the guest operating system is aware that it is executing on top of a hypervisor. Consequently, for operations that the guest knows it cannot perform directly on the physical hardware, it can explicitly request that the hypervisor perform the desired hardware manipulation on its behalf. Such calls into the hypervisor are referred to as **hypercalls**.

The manner in which a hypercall is performed is analogous to that in which an unprivileged application makes a system call to the operating system.
  1. The modified guest operating system packages the relevant information regarding its current state and the context of the request, and specifies the desired hypercall.
  2. Issuing the hypercall causes a trap, transferring control to the VMM.
  3. The hypervisor performs the requested operation and returns control to the guest, making any appropriate result data available to it.

This approach was adopted and popularized by **Xen**, originally an open-source research project at the University of Cambridge in the U.K. Xen was subsequently commercialized by XenSource, which was acquired by Citrix. Development of the open-source version continued (including contributions from the instructor's research group), and the open-source and commercial versions have diverged over time.

## 18. Binary Translation & Paravirtualization Quiz and Answers

Which of the following will cause a **trap** and consequent **exit** from the virtual machine to the hypervisor for ***both*** binary-translation and paravirtualized virtual machines? (Select one.)
  * Access of a page that is swapped
    * `CORRECT` - If the page is not present, it will be the hardware memory management unit (MMU) that will fail, resulting in passing of control to the hypervisor (i.e., regardless of the virtualization approach).
  * `INCORRECT` - Update to a page table entry
    * This is not always true; rather, it depends on whether or not the operating system has write permissions for the page tables that it uses.  
      * ***N.B.*** The next section will describe handling this situation.

## 19-20. Memory Virtualization

### **19

<center>
<img src="./assets/P03L06-017.png" width="650">
</center>

Thus far, the discussion of virtualization has focused primarily on the CPU. Consider now how to virtualize **memory**, beginning with the case of **full virtualization**.

Since the guest operating system is unmodified, it expects to see a contiguous, linear physical address space starting at physical address `0`, just as if it were managing the physical memory of a machine on which it was executing natively. Clearly, several guest operating systems can each believe that their respective memories begin at address `0`. It is therefore necessary to distinguish among *three* types of addresses.
  * **Virtual addresses (VAs)** - The addresses used by the applications executing within a guest
  * **Physical addresses (PAs)** - The addresses that the guest operating system considers to be the addresses of the underlying physical memory
  * **Machine addresses (MAs)** - The actual physical addresses on the underlying hardware platform

A corresponding distinction applies to the page numbers and page frame numbers associated with these addresses.

One possibility is to maintain **two levels of translation**. The guest operating system continues to maintain its page tables mapping virtual addresses to what it believes to be physical addresses (`VA → PA`). The hypervisor must in turn map these guest physical addresses to actual machine addresses (`PA → MA`).

Recall the motivation for providing hardware support for address translation (cf. P3L2). The MMU understands the organization of the page tables, and the TLB caches translations, thereby avoiding repeated software intervention to translate and validate memory references. With hardware that understands only a single level of translation, performing both translations separately on each reference would require performing one of them in software. Even if the other translation could take advantage of the hardware, incurring this additional overhead on *every memory reference* would make it very difficult to achieve near-native execution speeds.

A second possibility is for the hypervisor to maintain a **shadow page table**. By composing the two mappings described above, the hypervisor can establish a mapping *directly* from a guest virtual address to the corresponding machine address (`VA → MA`). It is this latter page table that is made available to the hardware MMU. Consequently, an application executing in the guest can issue its ordinary virtual addresses and have them translated directly by the hardware.

The difficulty now is that the hypervisor must keep the shadow page table consistent with the mappings established by the guest operating system.
  * For instance, on a context switch, it may be necessary to invalidate the previously valid shadow mappings.
  * To detect the installation of a new mapping, the hypervisor can **write-protect** the guest page table. An attempt by the guest operating system to write a new `VA → PA` mapping will then cause a trap to the hypervisor. The hypervisor can determine the machine address corresponding to that physical address and install the resulting `VA → MA` mapping in the page table used by the hardware.

Observe that this entire process is transparent to the guest operating system, which continues to maintain what it believes to be the page table used to access physical memory.

### **20. Paravirtualized**

<center>
<img src="./assets/P03L06-018.png" width="650">
</center>

In the case of **paravirtualization**, the guest operating system is aware that it is executing in a virtualized environment. Consequently, there is no longer a strict requirement that it be presented with a contiguous physical address space starting at address `0`.

In particular, the guest operating system can explicitly **register its page tables** with the hypervisor. This obviates the need to maintain both a guest page table and a corresponding shadow page table for use by the hardware.

Does this mean that the guest operating system can now be given permission to write directly to the page tables used by the hardware? If this were permitted, the guest could simply install a mapping to a machine page belonging to another VM and subsequently corrupt the contents of that page. Therefore, the hypervisor must still retain control over updates to these page tables. An attempted direct write to a protected page table would cause a trap to the hypervisor.

However, since the guest can be modified, consider an operation for which the operating system must install several new mappings. The guest can accumulate (i.e., **batch**) the page table updates and issue a *single hypercall* requesting that the hypervisor install all of them. In this manner, the cost of exiting the VM is amortized over multiple updates.

Other optimizations are possible by modifying the manner in which the guest manages memory to take into consideration the presence of other VMs on the machine. Furthermore, for both full virtualization and paravirtualization, a number of the overheads discussed above have been substantially reduced or eliminated by subsequent advances in hardware support.

## 21-24. Device Virtualization

### **21. Introduction**

<center>
<img src="./assets/P03L06-019.png" width="650">
</center>

In spite of the complexities discussed thus far, the virtualization of CPUs and memory is simplified considerably by the degree of **standardization** provided by an instruction set architecture (ISA). For instance, in supporting a particular ISA, the virtualization software can rely on the hardware manufacturers to hide many of the differences among their respective implementations of that ISA. Clearly, there will still be differences across ISAs (e.g., x86 vs. MIPS).

Consider now the diversity of **devices** relative to the number of different processor instruction sets. Even given a particular type of device, there is considerably less standardization with respect to both the details of the interface and the *semantics* of that interface (e.g., precisely how a particular network device responds to a request to transmit a packet).

In dealing with this diversity, virtualization solutions have adopted three principal models for device virtualization, discussed in the following sections. These models were developed prior to the introduction of virtualization-related extensions to processors and chipsets, which have since simplified certain aspects of device virtualization.

### **22. Passthrough Model**

<center>
<img src="./assets/P03L06-020.png" width="650">
</center>

In the **passthrough model**, a driver at the VMM level configures the permissions necessary for a guest VM to access a particular device. For instance, the VMM may make the memory corresponding to the device's control registers accessible to the guest.

Once this configuration is performed, the driver *in the guest VM* can directly manipulate the state of the physical device. Since subsequent device accesses bypass the hypervisor altogether, this model is also referred to as **VMM bypass**. The guest has exclusive access to the device and incurs very little virtualization overhead in accessing it.

Consider, however, the following implications of granting the guest such access.

**Device sharing** - How can another VM use the same device? One possibility is to repeatedly reassign the device, giving different VMs exclusive access to it at different points in time. Clearly, this does not permit concurrent access. Furthermore, depending on the capabilities of the device, continually changing the assignment may be infeasible or prohibitively expensive. Consequently, in practice this model makes it difficult to share devices.

**Device compatibility** - Since the driver in the guest actually controls the physical device, the machine on which the guest is launched must have the particular device expected by that driver. For instance, the fact that the machine has *some* network interface card is insufficient. It must have a network interface card that the guest's driver knows how to operate. This may be less restrictive in a server environment in which a relatively small number of different devices are commonly deployed.

**Migration** - Recall that a benefit of virtualization was the decoupling of a VM from the physical hardware on which it executes. Passthrough reintroduces a direct dependence on that hardware. In migrating the VM, it may now be necessary to capture device-specific state, including state resident on the device itself, transfer this state, and correctly configure the corresponding device at the destination. Consequently, the migration mechanism must incorporate knowledge of the particular devices involved.

### **23. Hypervisor-Direct Model**

<center>
<img src="./assets/P03L06-021.png" width="650">
</center>

A second possibility is for the hypervisor to **intercept every device access** attempted by the guest VM. Consider the path of an I/O request in the figure shown above.
  1. Upon intercepting the access, the hypervisor must determine what operation the driver in the guest VM was attempting to perform on the device that it believes to be present.
  2. The hypervisor translates this access into a generic representation of an I/O operation for the corresponding family of devices (e.g., a network or disk operation).
  3. This request traverses the I/O stack resident in the hypervisor. At the bottom of this stack is the driver for the *actual physical device*, which the hypervisor invokes to perform the requested operation on behalf of the guest.

Observe that the device expected by the guest and the device actually present on the machine need no longer be identical. The requisite translation and **emulation** are performed by the hypervisor. By once again decoupling the guest from the physical device, operations such as sharing the device among guests and migrating a guest to another machine are simplified.

However, the emulation step introduces additional latency on the path of each device access. Furthermore, there must be a means of providing the hypervisor with drivers for all of the devices to be supported. In incorporating these drivers, the hypervisor is also exposed to the complexity of the driver implementations and to any bugs therein.

This is the model originally adopted by **VMware ESX**. Recall from the earlier discussion of the bare-metal model why, given VMware's position in the server market, maintaining the requisite set of drivers was feasible.

### **24. Split-Device-Driver Model**

<center>
<img src="./assets/P03L06-022.png" width="650">
</center>

In the **split-device-driver model**, the functionality involved in servicing a device access is divided between a component in the guest VM and a component in the virtualization layer.
  * The **front-end driver** resides in the guest VM and presents the interface via which applications in that VM normally request operations on the device.
  * The **back-end** resides in the service VM (for a model incorporating such a VM) or in the host operating system (for a hosted model). Here the actual physical device can be controlled via the ordinary device driver that would be used by the corresponding operating system (e.g., Linux) if it were executing natively.

It is quite possible to use an unmodified driver for the physical device. However, the driver installed in the guest is specifically modified for this purpose. Consequently, this approach is applicable to **paravirtualized** guests.

Consider what happens when an application requests an I/O operation. From the application's perspective, the interface to the device can remain unchanged. The front-end driver effectively acts as a wrapper for this interface. Upon receiving the request, it packages the relevant information into a **message** and passes it to the back-end component in the service VM, which can then initiate the actual device access.

Recall that with the preceding model, the hypervisor had to intercept a series of accesses to the emulated device and, in effect, reverse engineer what the guest operating system was attempting to accomplish. In this case, the guest operating system, via the front-end driver, explicitly communicates the desired operation to the virtualization layer. This eliminates the corresponding device emulation overhead.

A further, somewhat more subtle benefit is that the back-end component receives requests from *all* of the guest VMs sharing the device. Consequently, it is in a position to decide which of these requests should next result in an actual physical device access. This permits finer-grained control over the policies used in sharing the device (e.g., with respect to fairness and priorities).

## 25. Hardware Virtualization

<center>
<img src="./assets/P03L06-023.png" width="650">
</center>

The mechanisms described for virtualizing processors, memory, and I/O illustrate both the complexity of implementing virtualization in software and the overheads that can be incurred in doing so. Given the potential of virtualization to address the rising costs of operating computing systems, hardware manufacturers began modifying their architectures to better support virtualization.

In the case of x86, virtualization-related extensions began appearing around 2005 (cf. AMD's *Pacifica* and Intel's *Vanderpool Technology*, or **Intel VT**). Consider some of the ways in which the hardware was modified.

**Processor virtualization** - The problems associated with the `17` instructions discussed previously were addressed by providing the means to trap and transfer control to the appropriate privileged software. Additionally, the two modes of execution introduced earlier, **root** (host) and **non-root** (guest), allow both the hypervisor and the guest operating system to execute in ring `0` in their respective modes.

The processor can now interpret a data structure describing the state of a virtual CPU (vCPU), referred to as a **virtual machine control structure (VMCS)** by Intel or a **virtual machine control block (VMCB)** by AMD. In addition to the state of the virtual processor, this structure provides information used to determine which operations should result in a transfer of control to the hypervisor.

For instance, consider a system call made by an application in a guest VM. A transition from the application to the guest operating system involves a change in privilege level. However, it may be entirely appropriate to handle this change *within non-root mode*. Given the requisite control information, the hardware can determine when an exit to root mode is necessary, thereby avoiding unnecessary intervention by the hypervisor.

**Memory virtualization** - Once the hardware recognizes the existence of VMs, it is possible to extend the hardware mechanisms for address translation (e.g., extended page tables) and to tag cached translations with an identifier for the corresponding VM.

Consider a context switch from one VM to another (also referred to as a **world switch**). The same virtual address in the two VMs may correspond to entirely different machine addresses. Without some means of distinguishing these translations, it would be necessary to invalidate the entries in the TLB belonging to the previously executing VM. With a **tagged TLB**, the MMU checks both the virtual address and the VM identifier. Only if *both* match can the cached translation be used. Consequently, translations can be retained across world switches, making such switches considerably more efficient.

**I/O virtualization** - In addition to changes to the processor, support for virtualizing I/O involves changes to the chipset, the interconnect, and the devices themselves.
  * For instance, a device supporting **multiple queues** can be viewed as having multiple logical interfaces, each of which can be assigned to a separate VM.
  * Improved **interrupt routing** permits an interrupt intended for a particular VM to be directed to the processor core on which that VM is executing.

Additional features provide stronger security guarantees for VMs (including protection from other VMs and from the hypervisor), as well as support for efficiently performing management operations in a virtualized environment. Finally, new instructions were added to the x86 ISA to exercise these capabilities (e.g., to transition between execution modes and to manipulate the state maintained in the per-VM control structures).

## 26. Hardware Virtualization Quiz and Answers

With hardware support for virtualization, guest virtual machines (VMs) can run unmodified and can have access to the underlying devices. Given this, do you think that the split-device driver model is still relevant?
  * `YES` - With the split-device driver model, all of the requests for device access are consolidated to the surface virtual machine (VM), which can make better decisions and can enforce stronger policies in terms of how the devices are shared (i.e., without otherwise relying on specific support for the desired sharing behavior on the actual physical devices).

## 27. x86 Virtualization Technology Revolution

<center>
<img src="./assets/P03L06-024.png" width="750">
</center>

The figure shown above summarizes the evolution of Intel's virtualization technology over several generations of hardware. In particular, observe that the changes have proceeded along three dimensions (referred to as *vectors* in the figure), corresponding to different components of the platform.

  * **Vector 1 (processor)** - Modifications to the CPU include addressing the problems with the previously non-virtualizable instructions and adding support for extended page tables.
  * **Vector 2 (chipset)** - Modifications pertaining to the entire chipset include support for technologies such as SR-IOV that facilitate I/O virtualization, as well as support for I/O routing and direct device access.
  * **Vector 3 (device)** - Advances in the technology on the device itself facilitate integrating devices into a virtualized environment. For instance, support for DMA remapping permits the device to transfer data to the appropriate region of memory, depending on the targeted VM. Furthermore, with multiple queues, a different logical interface to the device can be assigned to each VM.

The architectural modifications along the first vector are referred to as **VT-x** (with VT-x2, VT-x3, etc., in subsequent generations of processors), and those along the second vector as **VT-d**. The modifications along the third vector are incorporated into the **I/O virtualization** technology (IOV). In particular, **VMDq** stands for *virtual machine device queues*, i.e., support resident on the device.

## 28. Lesson Summary

This lecture introduced **system virtualization** and the principal approaches to virtualizing a physical platform. In particular, it examined mechanisms for **processor**, **memory**, and **device virtualization** used in systems such as Xen, KVM, and VMware's virtualization products.

Finally, the lecture discussed some of the advances in hardware support motivated by the need to efficiently virtualize the widely used x86 architecture.
