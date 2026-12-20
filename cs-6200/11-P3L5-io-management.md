# P3L5: I/O Management

## 1. Preview

It was previously indicated that a main role of operating systems is to manage the underlying *hardware*; however, to this point, discussion has focused on CPUs and memory. This lecture focuses on the **mechanisms** that operating systems use to represent and manage **I/O (input/output) devices**.

In particular, this lecture will examine the operating system stack for **block devices**, using **storage** as a representative example. Furthermore, in this context, the lecture will discuss **file systems** and their architecture, since ***files*** are the key operating system abstraction used by processes to interact with storage devices.
  * This lecture will describe the Linux file system architecture as a concrete example of this.

## 2. Visual Metaphor

<center>
<img src="./assets/P03L05-001.png" width="500">
</center>

**I/O management** involves managing the inputs and the outputs of a system. To illustrate some of the tasks involved in I/O management, consider the following analogy: I/O in a computing system is like a shipping department in a toy shop.

| Characteristic | Toy Shop Shipping Department | Operating System I/O Management |
| :---: | :---: | :---: |
| Have protocols | How/what parts come in, and how/what toys go out | Operating systems incorporate **interfaces** for different types of I/O devices; how these interfaces are used in turn determine the protocols used to access those types of I/O devices |
| Have dedicated handlers | Have dedicated staff to enforce shipping protocols | Operating systems have dedicated system components (e.g., **device drivers**, interrupt handlers, etc.) which are responsible for I/O management (i.e., interaction with the devices)  |
| Decouple I/O details from core processing | Abstracts shipping details (e.g., carriers used, shipping methods, etc.) from making toys | By specifying interfaces and by using a device driver model, operating systems abstract the details of the I/O device, hiding them from applications or from upper levels of the system software stack (i.e., other system software components) |

## 3. I/O Devices

<center>
<img src="./assets/P03L05-002.png" width="450">
</center>

The figure shown above is repeated from before (cf. P1L2), demonstrating the components of a computer system. Observe that the execution of applications does not only rely on the CPU and main memory, but also on many other different types of **hardware components**.

Some of these components are specifically tied to providing **inputs** (e.g., keyboard, microphone, and mouse), directing **outputs** (e.g., displays and speakers), or both (e.g., network interface and hard disk); correspondingly, these are referred to as **I/O devices**. The operating system integrates all of these devices into the overall computing system.

## 4. I/O Devices Quiz and Answers

For each of the following devices, indicate whether it is typically used for input (`I`), output (`O`), or both (`B`).
  * keyboard
    * `I`
  * speaker
    * `O`
  * display
    * `O`
  * hard disk drive
    * `B`
  * microphone
    * `I`
  * network interface card (NIC)
    * `B`
  * flash card
    * `B`

***N.B.*** In addition to these types of devices, there are many other types of devices. Furthermore, within each of these types of devices/categories, there are many concrete examples (e.g., different types of microphones, speakers, network interface cards, etc.). Therefore, operating systems must be designed in such a way that they can handle all of these different types of devices efficiently and in a straightforward manner.

## 5. I/O Device Features

<center>
<img src="./assets/P03L05-003.png" width="450">
</center>

As the figure shown above suggests, the devices space is extremely diverse, with variability in shape, size, hardware architecture, functionality provided (e.g., interfaces that applications use to interact with them), etc. Therefore, in order to simplify the discussion in this lecture, focus will be placed on key **features** of a device that enable the integration of the device into a system.

### **Basic I/O Device Features**

<center>
<img src="./assets/P03L05-004.png" width="400">
</center>

(***Figure Reference***: Arpaci-Dusseau, R.H. and Arpaci-Dusseau, A.C. *Operating Systems: Three Easy Pieces* (Chapter 36).)

<center>
<img src="./assets/P03L05-005.png" width="550">
</center>

Any device can be abstracted to have the set of **features** as in the figure shown above.
  * **Control registers**, which can be accessed by the CPU and that permit the CPU-device interactions. These are typically divided into:
    * **Command registers** - used by the CPU to control what exactly the device will do
    * **Data registers** - used by the CPU to control the data transfers in and out of the device
    * **Status registers** - used by the CPU to determine the current status of the device
  * Internally, the device incorporates all other device-specific logic in its **internals**.
    * **Microcontroller** - The device's own CPU, which controls all of the operations that actually occur on the device (which in turn may be influenced by the external/system CPU).
    * On-device **memory**
    * Other processing **logic** (e.g., special chips and/or hardware needed by the device itself, such as analog-to-digital converters, the network medium [fiber optics, copper wire, etc.], etc.)

## 6. CPU-Device Interconnect

Devices ***interface*** with the rest of the system via a **controller**, which is typically integrated as part of the device packaging. The controller is used to connect the device with the rest of the CPU complex via some **CPU-device interconnect** (i.e., some off-chip interconnect supported by the CPU which allows other devices to connect).

<center>
<img src="./assets/P03L05-006.png" width="650">
</center>

The figure shown above depicts a number of different devices that are interconnected to the CPU complex via **PCI (peripheral component interconnect) bus**, one of the standard methods for connecting devices to the CPU.
  * ***N.B.*** Modern platforms typically support **PCIe (PCI express)**, which is technologically more advanced (e.g., more bandwidth, faster, lower access latency, supports more devices, etc.) than its PCI-X (PCI extended) and PCI predecessors. For compatibility reasons, even modern platforms include some of these older technologies (typically PCI-X, which in turn is also compatible with PCI).

However, the PCI bus is not the only interconnect that is typically present. Other buses include:
  * **SCSI bus** (pronounced "scuzzy"), which connects SCSI disks
  * **Peripheral bus**, which connects certain devices (e.g., keyboards)
  * And others

The **controllers** that are part of the device hardware determine the type of interconnect that a given device can directly attach to. Furthermore, there are **bridging controllers** that can handle any differences between different types of interconnects. 

## 7. Device Drivers

<center>
<img src="./assets/P03L05-007.png" width="750">
</center>

Operating systems support devices via **device drivers**. The figure shown above depicts the position of the device drivers with respect to the remainder of the operating system and the actual hardware that they manage.

Device drivers are *device-specific* software components. Consequently, the operating system must include a device driver for each of the different types of hardware devices incorporated in the system.

Device drivers are responsible for all aspects of device access, management, and control. This includes the logic that determines:
  * How to pass requests from the higher levels of the system software and applications to the actual device
  * How the system should respond to device-level events (e.g., errors, response notifications, and other status change information)
  * More generally, any device-specific details regarding the configuration or operation of the device

The manufacturers (or designers) of the actual hardware devices are responsible for making the corresponding drivers available for the different operating systems (or versions of an operating system) on which a particular device is to be supported. For instance, one may have had to download a driver for a printer from a manufacturer such as HP.

Operating systems, in turn, standardize their interfaces to the device drivers. Typically, this is done by providing a **device driver framework**, within which the manufacturers can develop their specific device drivers, given the particular interfaces supported by the operating system.

In this manner, the developers of a device driver know exactly what is expected in terms of how the remainder of the operating system will interact with their device. Furthermore, the operating system need not depend on a particular device when there are multiple choices of devices providing the same functionality. For instance, for storage, there may be different types of hard disks from different manufacturers, or for networking, different types of network interface cards. Changing the underlying hardware component requires changing the device driver, but leaves the remainder of the operating system and the applications unaffected.

Thus, by standardizing the interfaces both for interacting with the devices and for developing and integrating the device drivers, the operating system achieves:
  * **Device independence** - The operating system need not be specialized to incorporate the functionality of each specific device.
  * **Device diversity** - The operating system can readily support arbitrarily different types of devices, simply by incorporating the corresponding device drivers.

## 8. Types of Devices

<center>
<img src="./assets/P03L05-008.png" width="750">
</center>

To deal with this considerable diversity, devices are roughly grouped into several categories.
  * **Block devices** (e.g., disks) - Data is transferred in and out of the device, and correspondingly in and out of the CPU complex at the other end, at the granularity of entire *blocks* of data. A key property is that individual blocks can be accessed directly. For instance, given ten blocks of data on disk, one can request to directly access the ninth block.
  * **Character devices** (e.g., keyboards) - These operate on a serial sequence of characters, supporting a *get character*/*put character* type of interface.
  * **Network devices** - These are a somewhat special case, falling somewhere between the preceding two categories. Although more than a character is delivered at a time, the granularity of the transfer need not correspond to a fixed block size. Consequently, this looks more like a stream of chunks of data of potentially different sizes.

In this manner, the interfaces from the operating system to the devices are standardized based on the *type* of device. For instance, the driver for a block device should support operations to read/write a block of data, whereas the driver for a character device should support operations to get/put a character from/to the device.

<center>
<img src="./assets/P03L05-009.png" width="750">
</center>

Internally, the operating system maintains a representation of each of the devices available on the platform. Typically, the **file** abstraction is used to represent the different devices. In this manner, the operating system can use the mechanisms it already incorporates for manipulating files to refer to and access the various types of devices.

Given that these files correspond to devices (i.e., they are not actual files), operations that manipulate the file (e.g., `read` and `write`) are handled in a device-specific manner.

In Unix-like systems, the devices appear as files under the `/dev` directory. These **special files** are themselves handled by a special file system, as they are not actually stored on the regular file system (e.g., `tmpfs` and `devfs` in different versions of Linux).

## 9. I/O Devices as Files Quiz and Answers

As indicated in the previous section, Linux represents devices as special files, and the operations on those files have some meaning that is device-specific. The following Linux commands all perform the same **operation** on an **I/O device** (represented as a **file**):
```sh
$ cp file > /dev/lp0
$ cat file > /dev/lp0
$ echo "Hello, world" > /dev/lp0
```

What **operation** do these commands perform?
  * Print something to the `lp0` printer device, where "`lp`" denotes the "line printer" and "`0`" denotes the first line printer (via `0`-index) that is identified by the Linux operating system.

## 10. Pseudo Devices Quiz and Answers

Examining further the notion of "special device" files, Linux also supports **pseudo** (or **virtual**) **devices**. These devices do not represent an *actual* hardware device and are not critical in gaining a basic understanding of file management, however, they are useful to introduce here nevertheless.

Given the following functions, name the **pseudo device** that provides the corresponding functionality.
  * Accept and discard all output (i.e., produces no output)
    * `/dev/null`
  * Produces a variable-length string of pseudo-random numbers
    * `/dev/random`
      * ***N.B.*** There is also an analogous `/dev/urandom`, which similarly allows to create files that contain pseudo-random bytes.

***References***:
  * [/dev/null](https://en.wikipedia.org/wiki/Null_device) (the Null device)
  * [/dev/random](https://en.wikipedia.org/?title=/dev/random)

## 11. Looking at `/dev` Quiz and Answers

As an exploratory quiz, run the command `ls -la /dev` in a Linux environment. What are some of the resulting **device names** observed? Indicate at least five such device names.
  * hard drive devices: `hda`, `sda`
  * terminal stations: `tty`
  * other devices: `null`, `zero`, `ppp`, `lp`, `mem`, `console`, `autoconf`
  * etc.

***Reference***: Ubuntu VM setup [instructions](https://www.udacity.com/wiki/ud923/resources/software/vm-setup)

## 12. CPU-Device Interactions

<center>
<img src="./assets/P03L05-010.png" width="800">
</center>

The principal manner in which PCI interconnects the devices and the CPUs is by making the devices accessible in much the same way that the CPUs access memory.

In particular, the device registers appear to the CPU as memory locations at specific physical addresses. When the CPU writes to one of these locations, the integrated memory/PCI controller recognizes that the access to this particular physical address should be routed to the corresponding device. Consequently, a portion of the physical address space of the computing system is dedicated to interactions with the device. This is referred to as **memory-mapped I/O**.

The portion of memory reserved for these interactions is controlled via a particular set of registers, the **base address registers (BARs)** (i.e., how much memory, starting at which address, is to be used by a particular device). These are configured during the boot process, the details of which are specified by the PCI configuration protocol.

Additionally, the CPU can access devices via special instructions. For instance, x86 platforms provide `in` and `out` instructions for accessing devices. Each instruction must specify the target device (i.e., the I/O port) and a value, held in a register, that is to be written out to the device or read from the device. This is referred to as the **I/O port** model.

<center>
<img src="./assets/P03L05-011.png" width="800">
</center>

In the opposite direction (i.e., from the device to the CPU complex), there are two possibilities. The device can generate an **interrupt** to the CPU, or the CPU can **poll** the device by reading its status register to determine whether the device has data for the CPU, a response to a previously issued request, or some other information.

There are overheads associated with both of these methods. Consider the corresponding trade-offs.

With **interrupts**, there is overhead associated with executing the interrupt-handling routine (i.e., the interrupt handler). In addition to the actual steps involved in handling the interrupt, there are operations to set and reset the interrupt mask, depending on which types of interrupts are permitted to interrupt the handler itself. Furthermore, there are indirect effects due to cache pollution associated with executing the handler. On the other hand, an interrupt can be triggered as soon as the device has a notification or some data for the CPU.

With **polling**, the operating system can choose to poll at convenient times (e.g., when the effects of cache pollution will be less pronounced). Although this eliminates some of the overheads, it may introduce delays in observing and subsequently handling an event. At the opposite extreme, continuously polling introduces CPU overheads that may be prohibitive if there are too few CPUs in the system or if the system is otherwise busy.

Whether to use interrupts or polling therefore depends on the particular device, the performance objectives (e.g., throughput vs. latency), the complexity of the interrupt-handling routine, and the characteristics of the load on the device (e.g., the input data rate and the output data rate that must be sustained), among other factors.

## 13. Device Access PIO

<center>
<img src="./assets/P03L05-012.png" width="650">
</center>

With just the basic support provided by an interconnect such as PCI and the corresponding PCI controller on the device, a system can access (i.e., request an operation from) the device via a method referred to as **programmed I/O (PIO)**. This method requires no additional hardware support.

With programmed I/O, the CPU both issues instructions to the device, by writing to the **command registers** of the device, and controls the movement of the data, by accessing the **data registers** of the device (i.e., either writing data to these registers or reading data from them).

<center>
<img src="./assets/P03L05-013.png" width="650">
</center>

For instance, consider a **network interface card (NIC)** as an example of a device accessed via programmed I/O. Suppose that a process executing on the CPU wishes to transmit some data that has already been formatted into a network packet. The following steps must take place:
  1. The CPU must write to a command register on the device. In particular, the command must instruct the device to perform a *transmission* of the data that the CPU is going to provide.
  2. The CPU must also copy the packet into the data registers of the device. Given that the amount of register space available on the device may be smaller than the size of the network packet, this step is repeated as many times as necessary in order to send the entire packet.

For instance, suppose that the packet is `1,500 bytes` in size, and that the data registers on the device (or the bus connecting the device to the CPU) are `8 bytes` wide. In this case, performing programmed I/O requires:
  * `1` CPU access to the device registers to write out the command
  * An additional `188` accesses to copy the packet (i.e., $1{,}500 / 8 \approx 188$)

Therefore, in total, the CPU must perform **`189` accesses** to the device-specific registers. Recall that, from the perspective of the CPU, these accesses look like store instructions. This gives some indication of the cost associated with performing programmed I/O.

## 14. Device Access DMA

<center>
<img src="./assets/P03L05-014.png" width="650">
</center>

An alternative to programmed I/O is to use devices that support **DMA (direct memory access)**. This technique relies on additional hardware support in the form of a **DMA controller**.

For devices supporting DMA, the CPU still writes commands to the command registers on the device. However, in order to control the movement of the data, the CPU now interacts with the DMA controller, configuring it to indicate which data is to be moved from the CPU's memory to the device.

The same mechanism can be used to move data in the opposite direction (i.e., from the device to the CPU). In this case, the device interacts with the DMA controller in order to effect the transfer.

<center>
<img src="./assets/P03L05-015.png" width="650">
</center>

Consider again the network interface card (NIC) example, this time to illustrate how the DMA-based interactions between the CPU and the device are carried out. As before, the data to be moved from the CPU to the device has already been formed into a network packet.
  1. The CPU must first write a command to the command register of the device, requesting that the packet be transmitted.
  2. This must be accompanied by an operation to configure the DMA controller with information regarding the **address in memory** and the **size** of the buffer containing the packet to be transmitted (i.e., the location of the data to be moved and the total amount of data to be moved).

Once this is done, the device can perform the requested operation. Observe that, from the perspective of the CPU, performing this transmission requires *one store instruction* to write the contents of the command register and *one operation* to configure the DMA controller. This appears to be a considerable improvement over the `189` store operations required in the programmed I/O example.

***N.B.*** The second step (i.e., configuring the DMA controller) is itself a non-trivial operation, requiring many more cycles than a store to memory. Consequently, for smaller transfers, programmed I/O can still perform better than DMA, given the complexity of this configuration step.

<center>
<img src="./assets/P03L05-016.png" width="650">
</center>

An important consideration in using DMA is that the buffer containing the data to be moved (or, conversely, the buffer into which the data is to be written) must be present in **physical memory** until the transfer completes. In particular, it cannot be swapped out to disk, since the DMA controller can only read and write data from/to physical memory.

Consequently, the memory regions involved in DMA operations are **pinned** (i.e., they are not swappable and must remain in physical memory).

## 15. DMA vs. PIO Quiz and Answers

For a hypothetical system, assume the following:
  * It costs `1` cycle to run a **`store` instruction** to a **device register**
  * It costs `5` cycles to configure a **DMA controller**
  * The PCI bus is `8` bytes wide
  * All devices in the system support *both* **DMA** and **PIO** access

With these assumptions in mind, which **device access method** is best for the following devices? (Indicate `PIO`, `DMA`, or `Depends`.)
  * Keyboard
    * `PIO` - It is unlikely for the keyboard to transfer very much data per keystroke, therefore a PIO approach is better, since configuring the DMA may be more complex than to simply perform one or two additional `store` instructions.
  * Network Interface Card (NIC)
    * `Depends` - If sending out small packets that require less than `5` `store` instructions to the device data registers (given that the difference between the `store` instruction and DMA controller is `1` vs. `5`, respectively), then it is better to perform `PIO`. Otherwise, if necessary to perform larger data transfers, then the `DMA` option may be better, since it is only necessary to configure the DMA controller and then issue the request.

***N.B.*** The answer depends heavily on the size of the data transfers.

## 16. Typical Device Access

<center>
<img src="./assets/P03L05-017.png" width="650">
</center>

Consider the typical manner in which a user process interacts with a device, as shown in the figure above. Suppose that the process needs to perform an operation requiring access to a hardware device (e.g., a `send` operation to transmit a network packet, or a `read` operation to read a file from disk).

  1. The process performs a **system call**, specifying the appropriate operation. In this manner, the process requests that the operating system (i.e., the kernel) perform the operation.
  2. The operating system executes the **in-kernel stack** corresponding to the particular device. For instance, in the case of the `send`, the TCP/IP stack is invoked to form the appropriate packet prior to sending the data out over the network. In the case of the `read`, the file system is invoked to determine which particular disk block contains the file data.
  3. The operating system invokes the appropriate **device driver** (i.e., the network device driver or the block device driver for the disk). It is the device driver that actually configures the request to the device.

On the network side, the driver writes out a record configuring the device to perform a transmission of the corresponding packet of data. On the disk side, the driver issues commands to the disk to configure the movement of the disk head, where the data is to be read from, etc.

The drivers issue these commands via the appropriate programmed I/O or DMA operations, in a device-specific manner. In particular, it is the driver that has knowledge of the registers available on the device, as well as of the other pending requests. Consequently, it is the responsibility of the driver to ensure that requests are not inadvertently overwritten or otherwise left undelivered to the device. All of this configuration and control is performed at the level of the device driver.

Finally, once configured, the **device** performs the actual request. In the case of the network card, the device transmits the data, and in the case of the disk, the device performs the block read from disk.

<center>
<img src="./assets/P03L05-018.png" width="650">
</center>

Any results of the request, or more generally any events originating at the devices, traverse this same call chain in the *reverse* direction (cf. the red arrows in the figure shown above).

## 17. OS Bypass

<center>
<img src="./assets/P03L05-019.png" width="650">
</center>

Is it necessary to go through the kernel in order to access a device? For certain devices, it is possible to configure the device so that it can be accessed directly from user level. This method of accessing the device is referred to as **operating system bypass**.

In particular, the device registers and any memory assigned for use with the device must be directly accessible to the user process. The operating system is involved in the initial configuration, i.e., ensuring that the memory corresponding to the registers and any shared data associated with the device is mapped into the address space of the user process. Once this is done, the operating system is no longer involved in the path from the user process to the device.

Since the intent is to avoid having the user process enter the operating system, the driver in this case must be a **user-level driver**. This is akin to a library with which the user process must be linked in order to perform the device-specific operations (e.g., accessing registers and configuring the device) ordinarily performed by the kernel-level driver. As with the kernel-level drivers, this code is typically provided by the manufacturer of the device.

Even when bypassing the operating system, it is necessary for the operating system to retain some **coarse-grained control** over the device (e.g., enabling/disabling the device, granting additional processes permission to use the device, etc.). To this end, the operating system relies on certain features of the device itself.

For instance, the device must have a sufficient number of registers for the operating system to map some of these registers into the user process, thereby allowing the process to perform the ordinary device operations (e.g., send/receive for a network device or read/write for a disk device). At the same time, the operating system must be able to retain control of the registers needed to perform the aforementioned coarse-grained configuration and control operations. If the device has too few registers, such that the same registers are reused for both data movement and these control operations, this cannot be done.

<center>
<img src="./assets/P03L05-020.png" width="650">
</center>

Furthermore, it may be necessary to share the same device among *multiple* user processes. In this case, a subset of the registers can be assigned to each of the user processes, to be controlled via the corresponding user-level drivers/libraries. The operating system must still retain coarse-grained control over how the device is used and whether any changes to this configuration are needed.

An additional consideration arises when multiple processes use the device at the same time. When the device has data to pass to one of the processes, it is now the *device* that must determine whether to pass the data to the address space of the first process or to that of the second process.

For instance, in receiving a network packet, the network device must itself determine which process is the intended recipient of the packet. Consider what this entails with respect to the networking protocols.
  * The device must look inside the packet to determine the port number for which the packet is intended.
  * The device must also know the port numbers associated with the sockets that the respective processes are using for communication.

Consequently, the device must perform some of the protocol processing in order to **demultiplex** the packets belonging to the different processes. More generally, the device must have demultiplexing capabilities in order to correctly deliver incoming data to the appropriate process.

In the regular device stack, these operations are performed by the kernel, which is aware of the resources allocated to each process and the mappings that each process has to the physical resources of the system. When the operating system is bypassed, these checks must be performed by the device itself.

## 18. Sync vs. Async Access

<center>
<img src="./assets/P03L05-021.png" width="650">
</center>

When a user process makes an I/O request, it typically requires some response from the device, even if this is simply a status indicating that the device has received the request and will perform the operation. What happens to the user process (or to the calling thread) once the I/O call has been made?

This depends on whether the I/O operation is **synchronous** or **asynchronous**.

For **synchronous I/O**, the process (or at least the calling thread) will be blocked. The operating system kernel places the thread on a wait queue associated with the corresponding device. Eventually, when the response to the request becomes available, the thread will once again become runnable. In the interim, the thread is blocked waiting for the response and cannot perform any other work.

For **asynchronous I/O**, the user process is allowed to continue executing as soon as it issues the I/O call. There are a couple of possibilities for obtaining the results of the operation.
  * At some later point, the process can check whether the results are ready and, if so, retrieve them.
  * Alternatively, the process can be notified by the device or by the operating system that the operation has completed and that the results are available at a particular location.

The benefit of the latter approach is that the process need not periodically check whether the results are available. This is somewhat analogous to the earlier discussion of polling vs. interrupt-based interfaces.

***N.B.*** Recall the discussion of asynchronous I/O in the context of the *Flash* paper (cf. P2L5). In that case, the solution to avoid blocking the requesting process involved creating separate threads to perform the I/O operations, which were themselves *synchronous*, blocking operations. Here, the discussion pertains to support for asynchronous I/O operations within the operating system itself.

## 19. Block Device Stack

<center>
<img src="./assets/P03L05-022.png" width="650">
</center>

Consider in greater detail how block devices are used, referring to the figure shown above. Block devices (e.g., disks) are typically used for storage, and the corresponding storage-related abstraction used by applications is a **file**. A file is a logical unit of storage, mapped to some underlying physical storage location.

At the uppermost level of the stack, applications do not have to consider the details of the disks (e.g., issuing operations to seek particular blocks, sectors, etc.). Applications request that operations be performed on *files*.

Below this file-based interface is the **file system**. Given the read and write requests issued by applications, the file system maintains the information necessary to determine where a file is located, how to access it, which particular portion of the file needs to be accessed, what permission checks must be performed, etc., and ultimately to initiate the access.

It is desirable to have some flexibility in the details of how a file system lays out files on disk and how it performs these accesses. Accordingly, operating systems allow a file system to be modified or even replaced in its entirety with a different file system. To facilitate this, the operating system specifies the **interfaces** to the file system.
  * With respect to the interaction of applications with the file system, the norm is the POSIX API, including the aforementioned `read`, `write`, and `open` system calls.
  * There are also standard APIs specifying how the file system interacts with the underlying storage devices and with other components of the operating system.

If the files reside on block devices, at the lowest level the file system must interact with these devices via their device drivers. Consider the different types of devices on which the files may reside (e.g., SCSI or IDE hard disks, USB drives, solid-state disks, etc.). The actual interactions with these devices require protocol-specific APIs. Furthermore, even though these are all block devices, there may be differences in the types of errors they report and in the manner in which they report them.

To mask these differences, the block device stack incorporates an additional layer, the **generic block layer**. This provides an interface, standard within a particular operating system, to all types of block devices. The full set of device features is still accessible via the device driver, although some of these features may be abstracted away by the generic block interface used by the file system.

Consider now what happens when a user process wishes to read or write a portion of a file.
  1. The process invokes the corresponding `read` or `write` operation via the POSIX API.
  2. Based on the information it maintains, the kernel-level file system determines the particular device to access, as well as the particular block on that device corresponding to the requested region of the file.
  3. The resulting generic *read block* or *write block* operation is passed to the generic block layer. This layer knows how to pass the operation to the particular driver, as well as how to interpret the error messages, notifications, and responses generated by that driver.
  4. The driver handles the remaining low-level differences among the devices, using the specific protocol required by the particular device.

## 20. Block Device Quiz and Answers

As indicated in the previous section, system software can access devices directly. In Linux, the command `ioctl()` (I/O control) is used to directly access and manipulate a device via the device's control registers.

<center>
<img src="./assets/P03L05-023.png" width="350">
</center>

In the code snippet shown above, complete the call to `ioctl()` to determine the **size** of a **block device**.
  * `BLKGETSIZE` - This argument is specified in the Linux header file `fs.h`. When `ioctl()` is executed, the memory location that is pointed to by the variable `numblocks` is populated with the returned value from `ioctl()`.

***References***:
  * [`ioctl` man page](https://man7.org/linux/man-pages/man2/ioctl.2.html)
  * [`ioctl_list` man page](https://linux.die.net/man/2/ioctl_list)

## 21. Virtual File System

<center>
<img src="./assets/P03L05-024.png" width="650">
</center>

Recall from the block device stack shown previously that having well-defined interfaces between applications and the kernel-level file system facilitates changing the implementation of the file system without modifying the applications. Similarly, the particular type of device used by a file system can be changed without requiring modifications further up the stack.

However, what if it is desirable for applications to see files distributed across multiple devices as belonging to a *single* file system? What if, additionally, different file system implementations work better with different types of devices? Finally, what if some of the files do not reside on any of the devices local to this machine, and must be accessed over the network?

<center>
<img src="./assets/P03L05-025.png" width="650">
</center>

To accommodate these differences, operating systems such as Linux incorporate a **virtual file system (VFS)** layer. The VFS hides from applications the details of the underlying file systems (e.g., whether there are one or several file systems, whether these use one or more local devices or refer to remote servers and use remote storage, etc.).

Applications continue to interact with the VFS via the same API (e.g., the POSIX API). In turn, the VFS specifies a more detailed set of file-system-related **abstractions** that each of the underlying file systems must implement in order to perform the necessary translations.

## 22. Virtual File System Abstractions

<center>
<img src="./assets/P03L05-026.png" width="650">
</center>

The virtual file system supports several key **abstractions**.

First, the **files** themselves are the entities on which the VFS operates. The operating system represents files via **file descriptors**. A file descriptor is created when a file is opened, and is used subsequently to identify the particular file on which an operation is to be performed (e.g., read, write, lock the file, send the file, and ultimately close the file).

For each file, the VFS maintains a persistent data structure referred to as an **inode**. Among the information maintained in the inode is a list of all of the data blocks corresponding to the file. It is from this that the inode derives its name (i.e., an *index node* for the file). Additional information associated with the file includes its permissions, its size, whether it is locked, etc.

The inode is a standard data structure in Unix-based systems. Recall that a file need not be stored contiguously on disk. Its constituent blocks may be distributed throughout the storage medium, hence the importance of maintaining this index.

Files are organized into **directories**. From the perspective of the VFS (and more generally in Unix-based systems), a directory is itself a file. However, its contents include information about files and their inodes, via which the corresponding data blocks can be located. Consequently, the VFS interprets the contents of a directory somewhat differently.

To facilitate certain directory operations, Linux maintains a data structure referred to as a **dentry** (directory entry). Each dentry object corresponds to a single component of the path being traversed in order to reach a particular file.

For instance, to reach a file in the instructor's directory, `ada`, it is necessary to traverse the path `/users/ada`. In the process, the VFS creates a dentry for each of the following path components:
  * `/` (i.e., the root directory of the file system)
  * `/users`
  * `/users/ada`

Why is this useful? Suppose it is subsequently necessary to locate another file also residing in the directory `ada`. In order to reach `ada` and ultimately locate this second file, it would otherwise be necessary to traverse the entire path again, rereading the files corresponding to each of the intervening directories. Accordingly, the file system maintains a cache of the directory entries that have been visited, referred to as the **dentry cache**.

***N.B.*** This is *soft state*. There is no persistent on-disk representation of the dentry objects themselves. These are maintained by the operating system in memory.

Finally, the **superblock** abstraction provides information regarding the layout of a particular file system on a storage device. This is akin to a map via which the file system can determine how the various persistent data elements (e.g., inodes and the data blocks belonging to the different files) are organized on disk. Each file system also maintains additional metadata in the superblock to facilitate its operation. Precisely what information is maintained in the superblock and how it is stored varies among file systems, hence the designation *file-system-specific* information.

## 23. VFS on Disk

<center>
<img src="./assets/P03L05-027.png" width="650">
</center>

The VFS data structures are software entities, created and maintained by the file system component of the operating system. However, with the exception of the dentries, the components described previously correspond to blocks present on disk.

Consider the two **files** (green and blue) in the figure shown above. When written to disk, each file occupies a number of blocks, which need not be contiguous.

The **inodes** keep track of all of the blocks corresponding to each of these files. Since these are persistent data structures, they too must reside somewhere on disk. For simplicity, the figure depicts two blocks corresponding to the inodes for the two files.

In order to interpret this information (i.e., to distinguish an inode from a data block, a free block, etc.), the **superblock** maintains an overall map of the layout on the device. This information is used for:
  * **Allocation** - Locating free blocks to allocate in response to a request to create a new file or to write to a file
  * **Lookup** - Locating a particular portion of a particular file

## 24. ext2 Second Extended Filesystem

<center>
<img src="./assets/P03L05-028.png" width="650">
</center>

As a concrete example of a file system supported on disk devices, consider **ext2** (Extended Filesystem, version 2). This was the default file system in several versions of Linux, subsequently replaced by ext3 and more recently by ext4. Although discussed here in the context of Linux, ext2 is also available for other operating systems.

A disk partition used for an ext2 file system in Linux is organized as shown in the figure above. The first block (i.e., block `0`) is unused by the Linux file system and often contains the code to boot the computer. The remainder of the partition is divided into **block groups**. The sizes of these groups are independent of the physical organization of the disk (e.g., cylinders, sectors, etc.).

Consider the organization of an individual block group as depicted above.

The first block shown is the **superblock**, containing overall information regarding the block group (e.g., the number of inodes, the number of disk blocks, and information regarding the free blocks).

The state of the block group is further described by the **group descriptor**. This includes the locations of the bitmaps discussed below, the number of free inodes, the number of directories, etc. This information is useful when allocating files, since ext2 attempts to balance the allocation of directories and files across the various block groups.

The **bitmaps** facilitate quickly locating a free block or a free inode. For each inode and each data block in the group, the corresponding bitmap indicates to the upper-level allocators whether that inode or data block is free or is already in use by a file or directory.

Next are the **inodes**, numbered from `1` up to some maximum number. In the ext2 example, each inode is a `128`-byte data structure describing exactly one file. It contains information regarding the owner of the file, accounting information such as that returned by the `stat` system call, and information for locating the actual **data blocks** (i.e., the blocks containing the file data).

***N.B.*** Recall that a directory is itself a file. It is in the upper layers of the file system software stack that the dentry data structures are created for the respective directory components.

## 25. inodes

<center>
<img src="./assets/P03L05-029.png" width="650">
</center>

Recall that **inodes** play a key role in keeping track of how a file is organized on disk, inasmuch as they incorporate an index of the disk blocks corresponding to the file.

A file is uniquely identified within its file system by its inode. Since the inodes are uniquely numbered, the number of the corresponding inode is used to identify the file. The inode itself contains a list of the blocks that, when pieced together, constitute the actual file (i.e., an index into the blocks of the underlying storage device).

In addition to this list, the inode contains other metadata useful in determining whether a particular file access is legal, keeping track of the status of the file (e.g., whether it is locked), etc.

As a simple example, consider the mapping of a file name to an inode in the figure shown above. Suppose, for simplicity, that an inode corresponds to a block. The file name `jeep` points to block `19`, i.e., the inode for this file. The contents of this inode block identify the other blocks constituting the contents of `jeep`. Observe that the file currently has five blocks allocated to it (`9`, `16`, `1`, `10`, and `25`).

<center>
<img src="./assets/P03L05-030.png" width="650">
</center>

Suppose that additional storage is needed for this file as a result of appending more data to it. The file system allocates a free block (in this case, block `30`) and correspondingly updates the inode data structure, indicating that the next entry in the list of blocks is `30`. The resulting representation of the file on disk is shown above.

<center>
<img src="./assets/P03L05-031.png" width="650">
</center>

The benefit of this organization is the ease with which both **sequential** and **random** accesses to the file can be performed.
  * For sequential access, it is sufficient to obtain the next entry in the list of blocks.
  * For random access, given the block size, it is straightforward to compute which particular block reference in the list is needed.

The drawback is that the **size of the file** is limited by the total number of blocks that can be indexed via this linear data structure.

For instance, suppose that an inode occupies `128 bytes`, and that it contains *only* indexes to blocks on disk. If `4 bytes` are needed to address an individual block, at most $128 / 4 = 32$ block pointers can be included in the inode (even assuming that there is no metadata whatsoever in the inode). For a block size of `1 KB`, the maximum file size that can be addressed in this manner is therefore only `32 KB`, which is quite restrictive.

## 26. inodes with Indirect Pointers

<center>
<img src="./assets/P03L05-032.png" width="650">
</center>

One solution to the preceding problem is to use **indirect pointers**. Consider the organization of the inode shown above. As before, the inode contains metadata and pointers to blocks of data. First is the metadata (e.g., who owns the file, when the file was last accessed, etc.), followed by the block pointers.

The first set of pointers are **direct pointers**, each pointing directly to a block on disk containing file data. Using the same example as before (`1 KB` blocks and `4 bytes` to address an individual block), each such entry in the inode points to `1 KB` of file data.

In order to increase the number of disk blocks addressable via a single entry while keeping the inode small, an **indirect pointer** points to a block containing an entire set of *pointers*. Given the block and pointer sizes in this example, this block can contain $1{,}024 / 4 = 256$ pointers. Consequently, a single indirect pointer can address `256 KB` of file contents. Observe how substantially the maximum file size can be increased by using just *one* entry in the inode in this manner.

For still larger files, a **double indirect pointer** can be used. This points to a block containing pointers to blocks which in turn contain pointers to data blocks. Since each block of pointers contains `256` entries, a double indirect pointer can address $256 \times 256 \times 1\,\mathrm{KB} = 64\,\mathrm{MB}$ of file data. The same idea can be applied to triple indirect addressing, etc.

<center>
<img src="./assets/P03L05-033.png" width="650">
</center>

The benefit of indirect pointers is that it is possible to continue using relatively small inodes while supporting very large files. The drawback is the potential **slowdown in file access**.

For instance, in accessing a portion of a file via a direct pointer, it is first necessary to access the inode itself, which may reside on disk. From the inode, the pointer to the particular data block is obtained, and the data block can then be accessed. Consequently, at most `2` disk accesses are needed for this file access.

Consider the corresponding sequence of disk accesses for a double indirect pointer.
  1. Access the block containing the inode.
  2. Access the first-level addressing block.
  3. From there, access the second-level addressing block.
  4. Finally, access the block containing the data.

Thus, for a single file operation, up to `4` disk accesses may be required, corresponding to a factor of `2` degradation in performance in this example.

## 27. inode Quiz and Answers

<center>
<img src="./assets/P03L05-034.png" width="350">
</center>

An **inode** has the structure shown above, where each block pointer (both direct and indirect) is `4 bytes` long in size.

If a block on disk is `1 KB`, what is the **maximum** file size that can be supported by this inode structure? (Round to the nearest `GB`.) 
  * `16 GB` - `1` block addresses `256` pointers (i.e., $\frac{1\,\text{pointer}}{4\,\text{bytes}} \times 1024\,\text{bytes}$), therefore the total file size is $(12 + 256 + 256^2 + 256^3\,\text{ blocks}) \times 1\,\mathrm{KB}/\text{block}$.
    * ***N.B.*** Properly rounding up results in `17 GB` or `16 GiB` (where `1 GB` is $10^{3}$ bytes and `1 GiB` is $2^{10}$ bits)

Similarly, what is the **maximum** file size if a block on disk is `8 KB`? (Round to the nearest `TB`.)
  * `64 TB` - `1` block addresses `2048` pointers (i.e., $\frac{1\,\text{pointer}}{4\,\text{bytes}} \times 8 \cdot 1024\,\text{bytes}$), therefore the total file size is $(12 + 2048 + 2048^2 + 2048^3\,\text{ blocks}) \times 8\,\mathrm{KB}/\text{block}$.

To determine these results, it is necessary to add up the sizes that can be addressed with each type of different pointer included in the inode data structure. Per the results, by increasing the block size from `1 KB` to `8 KB`, the corresponding use of non-linear data structures achieves a much larger increase in the maximum file size (`16 GB` to `64 TB`, respectively).

***Reference Notes***:
  * Maximum File Size calculations
```
maximum_file_size = number_of_addressable_blocks * block_size
```
where:
```
number_of_addressable_blocks = 12 + blocks_addressable_by_single_indirect + blocks_addressable_by_double_indirect + blocks_addressable_by_triple_indirect
```

## 28. Disk Access Optimizations

<center>
<img src="./assets/P03L05-035.png" width="650">
</center>

File systems employ several techniques to minimize accesses to disk and thereby reduce the overheads associated with file access.

**Caching/buffering** - Recall that hardware caches temporarily hold recently used data in order to avoid accessing main memory. Similarly, file systems rely on **buffer caches**, except that these caches reside in main memory and are used to reduce the number of accesses to disk.

With caching, reads and writes to the file are performed via the cache. Periodically, any changes to the file that have yet to be reflected in permanent storage are flushed from memory to disk. By performing these flushes only periodically, the cost of a disk access can be amortized over multiple intervening writes that hit in the cache. File systems also support flushing via the `fsync` system call.

**I/O scheduling** - The I/O scheduler determines the order in which disk access operations are performed. The intent is to reduce the amount of disk head movement, which is a slow operation. This can be accomplished by maximizing the number of sequential accesses, for which the requisite head movement is relatively inexpensive, and minimizing the number of random accesses, for which it is expensive.

For instance, suppose that a request to write block `25` is issued, followed by a request to write block `17`. If the disk head is currently at position `15`, the I/O scheduler can reorder these operations so as to write block `17` first, followed by block `25`.

**Prefetching** - For many workloads, there is considerable locality in the manner in which a file is accessed. In particular, given an access to one data block, it is likely that the subsequent blocks will also be accessed. File systems can take advantage of this property by fetching multiple blocks of a file upon an access to a single block.

Clearly, this consumes additional disk bandwidth to move a larger amount of data from disk into main memory (in the example shown above, $3\times$ as much data). However, by potentially servicing more of the subsequent accesses from the cache (i.e., increasing the cache hit rate), the access latency can be reduced considerably.

**Journaling** - Recall that I/O scheduling reduces the number of random accesses. However, in the preceding example, the data for blocks `17` and `25` is still in memory, waiting for the I/O scheduler to appropriately interleave the requests. If the system crashes in the interim, this data will be lost. How can the data be written to disk while still reducing the amount of random access required?

With journaling, the updates are written to a **log**, thereby avoiding the random accesses that would be involved in immediately writing the data to its proper locations on disk. The log contains a description of the write that is to take place. For instance, in a simplified representation, specifying the block, the offset, and the value to be written suffices to describe an individual write.

The successors to ext2 (i.e., ext3 and ext4) are examples of file systems that use journaling. Periodically, the updates recorded in the journal must be applied to the appropriate locations on disk. Otherwise, the journal would grow indefinitely and it would become increasingly difficult to locate anything in it.

In summary, each of these four commonly used techniques contributes to reducing file system overheads and latencies, by increasing the likelihood of accessing data from memory, avoiding waits for slow disk head movements, and reducing both the total number of disk accesses and, in particular, the number of random accesses.

## 29. Lesson Summary

This lecture discussed how operating systems manage **I/O devices**, focusing in particular on the operating system stack for **block-based storage devices**. In this context, the lecture examined how **file systems** manage the storage of files on block devices, using the Linux file system architecture as a concrete example.
