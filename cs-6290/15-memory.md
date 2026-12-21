# Memory

## 1. Lesson Introduction

This lesson will discuss how different types of memory work, as well as why we cannot have memory that is simultaneously large, fast, *and* cheap.

This lesson will also describe how memory chips can pack so many bits in such a relatively small physical space.

## 2. How Memory Works

<center>
<img src="./assets/15-001.png" width="650">
</center>

This lesson will examine how memory works, and with particular focus on the following topics:
  * Memory technology - SRAM and DRAM (i.e., what do these mean, and how do they work)
  * Why is main memory so slow?
  * Why not simply use cache-like memory in place of main memory in order to improve its speed?
  * What occurs on cache miss and consequent main-memory access?
  * How can main memory be made to be faster (i.e., reducing the latency resulting from a cache miss)?

## 3-5. Memory Technology: SRAM and DRAM

### 3. Introduction

<center>
<img src="./assets/15-002.png" width="650">
</center>

There are two principal memory technologies, defined as follows:
  * ***static* random access memory (SRAM)**
  * ***dynamic* random access memory (DRAM)**

***N.B.*** In both types of memory, **random** access refers to the fact that any memory location can be accessed arbitrarily/randomly by address, without otherwise requiring full traversal of all memory locations to reach a given address. Conversely, **sequential** access (e.g., tape) requires scanning through the entire memory in order to reach a given address.

The key ***differences*** between static and dynamic random access memories is with respect to this static vs. dynamic behavior, which is characterized as follows:

| Random Access Memory Type | Data Retention* | Transistors per Bit | Overall Speed |
|:--:|:--:|:--:|:--:|
| Static (SRAM) | The data is ***retained*** as long as power is supplied | Requires ***several*** transistors per memory bit | Generally ***faster*** |
| Dynamic (DRAM) | The data is ***lost*** (i.e., even if power is supplied), unless the data is refreshed periodically (i.e., read out and write back in on a regular basis) | Only requires ***one*** transistor per memory bit | Generally ***slower*** |
* ****N.B.*** Both types of random access memory ***lose*** data when power is ***not*** supplied.

Therefore, the corresponding trade-offs are with respect to speed and simplicity vs. cost, i.e.,:
  * SRAM is more expensive and more complex to implement, but provides better speed
  * DRAM is less expensive and simpler to implement, but is slower

Next, we will consider what ***one*** memory bit looks like in the context of these respective memory types.

### 4. One Memory Bit: SRAM

<center>
<img src="./assets/15-003.png" width="650">
</center>

First, consider one memory bit in **static random access memory (SRAM)** (as in the figure shown above).

The **bit** sits at the intersection of a **wordline** (which traverses many such bits) and the corresponding **bitlines** (which also in turn traverse many such bits); effectively, the memory is a ***matrix*** of such memory cells.
  * ***N.B.*** Dynamic random access memory (DRAM) similarly is comprised of intersecting wordlines and bitlines (as will be discussed shortly, in the next subsection).

<center>
<img src="./assets/15-004.png" width="150">
</center>

The **wordline** controls a transistor (as in the figure shown above), which in turn closes or opens to correspondingly connect the bitline to the wordline.

<center>
<img src="./assets/15-005.png" width="200">
</center>

Therefore, to access the corresponding **memory cell** (as in the figure shown above), the wordline is activated to correspondingly open the transistor, thereby connecting the memory cell to the bitline. Consequently:
  * To ***write*** data to the memory cell, the bitline is set to the appropriate value (e.g., $b$ ), which in turn is stored in the memory cell
  * To ***read*** data from the memory cell, the bitline is "released," and consequently the memory cell "emits" its data value which in turn is "detected" by the bitline

In static random access memory (SRAM), the memory cell itself consists of two complementary ***inverters***, with each inverter in turn composed of two constituent transistors (which are necessary to create an inverting gate).
  * With respect to ***reading*** data from the memory cell:
    * If a signal `1` is fed into the memory cell from the transistor, then the top inverter flips it and outputs `0`, which in turn is similarly inverted back to `1` in its corresponding output.
    * Once the transistor signal is disconnected (sending corresponding signal `0`), the memory cell consequently will ***retain*** this value (i.e., similarly inverting `0` to `1`, and then inverting back to `0`).
      * This ***feedback loop*** is essentially ***amplified*** by the inverters at any given time.
  * Conversely, with respect to ***writing*** data to the memory cell:
    * If a signal `1` is sent to the memory cell, the bottom inverter effectively works "against" this signal, because it is attempting to invert this signal to `0`.
    * However, by connecting the memory cell to the bitline (i.e., via its other terminal/connector), if a ***stronger*** signal `1` is received via the connected bitline (as compared to the relatively smaller/weaker inverters), this correspondingly "overpowers" the inverters and "forces" the intended state (i.e., signal `1`) on the memory cell accordingly.

<center>
<img src="./assets/15-006.png" width="300">
</center>

To further enhance this "reinforcement" effect, typically two such transistors are connected to the ***same*** memory cell (as in the figure shown above), with their bitline-connected terminals connected to respective bitlines having complementary bit values (i.e., $b$ and $\bar b$ ).
  * For example, with a bitline signals of $b = 1$ and complement $\bar b = 0$ , this further "overwhelms"/"coerces" the memory cell into having a value ***written*** to it.
  * Similarly, if connecting both bitlines for ***reading***, the corresponding complementary pair will be read out to the respective bitlines (i.e., $b$ and $\bar b$ ). Furthermore, the difference between the bitlines can be examined to more quickly detect the target data value being read from the memory cell accordingly.

To reiterate, by virtue of the ***weak*** constituent transistors of the inverters, connection of the bitlines will generally dictate the behavior of the inverters, and correspondingly examination of the ***difference*** between the (complementary) bitlines (i.e., in particular, in which "direction" this difference moves towards) is sufficient for reliable reading and writing operations with respect to a given memory cell (i.e., as opposed to having to examine ***each*** individual bitline's crossing across a threshold).
  * By initializing the bitlines near the midpoint between `1` and `0`, on activation of the wordline, this in turn initiates the action of the memory cell to "push"/"pull" against the bitlines to quickly converge towards a stable, detectable "difference" between the bitlines accordingly.

### 5. One Memory Bit: DRAM

<center>
<img src="./assets/15-007.png" width="650">
</center>

In **dynamic random access memory (DRAM)** (as in the figure shown above), there is similarly a **transistor** which is activated by the **wordline** and correspondingly connects the **memory cell** to the **bitline**, however, this is the ***only*** transistor. Furthermore, the **memory cell** is comprised of a simple ***capacitor*** (i.e., rather than a pair of inverters).
  * To ***write*** data to the memory cell, the wordline is activated, and then consequently the bitline signal (e.g., `1`) is fed into the memory-cell capacitor, which in turn effectively charges the capacitor. Furthermore, on deactivation of the wordline, this charge is subsequently retained in the capacitor accordingly (analogously, a writing bitline signal of `0` would result in a discharge of the capacitor into the bitline and consequent stored value of `0`, i.e., no charge held by the memory-cell capacitor, which it subsequently retains on disconnection of the wordline).
  * Correspondingly, the data bit is effectively stored by the capacitor (i.e., `1` holds a charge, while `0` holds "no" charge).

However, there is an inherent ***problem*** here: The transistor itself is ***not*** a "perfect" switch, but rather it is slightly "leaky." In contrast, the inverters of the static random access memory (SRAM) are sufficiently strong to retain the charge, and are even tolerant of slightly leaky bitline-connecting transistors (i.e., the memory-cell inverters can still retain the charge/state reliably nevertheless).

Because of this "leakiness," the dynamic random access memory (DRAM) memory cell ***loses*** the stored-bit information over time, which consequently necessitates a period reading out of the bit and writing the bit back in at full voltage to restore the "true" value of the memory cell.

Another ***problem*** with the dynamic random access memory (DRAM) memory cell (which is not otherwise present in the static random access memory [SRAM] memory cell) is that once the wordline is activated, the memory-cell capacitor consequently "drains" into the bitline; while this value can be detected by the bitline, the memory-cell capacitor is no longer fully charged as a result. This is correspondingly called a **destructive read**, i.e., on reading of the memory-cell bit value, it must be immediately written back in, in order to restore the intended data (i.e., the value is lost upon being read).

<center>
<img src="./assets/15-008.png" width="150">
</center>

Note that the static random access memory (SRAM) memory cell is called a **6 transistor (6T) cell** (i.e., two bitline-connecting transistors, and a pair of memory-cell inverters which are each comprised of two constituent transistors apiece), and by contrast the dynamic random access memory (DRAM) memory cell is correspondingly called a **1 transistor (1T) cell** (i.e., the single transistor connected to the memory-cell capacitor).
  * Correspondingly, the area occupied by a static random access memory (SRAM) memory cell is that of the six constituent transistors.
  * Conversely, the area occupied by the dynamic random access memory (DRAM) memory cell appears as though it would correspond to the area of its one constituent transistor and associated memory-cell capacitor. Furthermore, the larger the memory-cell capacitor, the longer that it can retain its stored data value (i.e., `1` or `0`) before it is "lost," therefore it is desirable to maximize this area accordingly.
    * ***N.B.***  A capacitor can be viewed as two metal plates which are placed in close proximity to each other (as in the figure shown above). Furthermore, in general, the capacitance (and corresponding ability to retain charge) is directly proportional to the common area of the plates.

<center>
<img src="./assets/15-009.png" width="100">
</center>

In fact, rather than increasing the area of the memory-cell capacitor, in a dynamic random access memory (DRAM) memory cell, the transistor and capacitor are built into a single-transistor component via a corresponding technology called a **trench cell** (as in the figure shown above).
  * With a trench cell, one end of the transistor is "buried" deeply into the silicon substrate during manufacture of the transistors-based memory chip. This allows for relative isolation of the transistor subcomponent itself.

As a final note, observe that the dynamic random access memory (DRAM) memory cell can be relatively small compared to the corresponding static random access memory (SRAM) memory cell, because the former does not require an additional bitline to achieve an equivalent memory cell (and correspondingly requires less wiring as well, all else equal).

## 6. Dynamic Random Access Memory (DRAM) Technology Quiz and Answers

<center>
<img src="./assets/15-011A.png" width="650">
</center>

Why not use a "normal" transistor and a capacitor to construct a dynamic random access memory (DRAM) memory cell? (Select the correct choice.)
  * The trench cell is easier to make
    * `INCORRECT` - Embedding the trench cell into the silicon substrate is generally a more complex manufacturing operation than simply using equivalent discrete subcomponents
  * The trench cell is more reliable
    * `INCORRECT`
  * The trench cell enables manufacturing DRAM chips more cheaply
    * `CORRECT` - While it seems paradoxical that a trench cell is more complex to manufacture (and therefore presumably more expensive to manufacture accordingly), recall (cf. Lesson 1) that the cost of manufacturing a chip grows quickly with the total area of the chip, and correspondingly, since the trench cell occupies a lot less per-unit-area of the chip than an equivalent discrete transistor/capacitor combination, consequently this net reduction in area per-unit-memory-cell offsets the associated added-complexity-of-manufacturing cost 

## 7-10. Memory Chip Organization

### 7. Part 1

<center>
<img src="./assets/15-012.png" width="550">
</center>

Having seen what a *single* bit looks like (cf. Sections 3-5), now consider the *entire* chip's organization (as in the figure shown above).

<center>
<img src="./assets/15-013.png" width="550">
</center>

Recall (cf. Section 4) that there are **wordlines** which activate **memory cells**; there are several such wordlines (as in the figure shown above, denoted by green horizontal lines).

Among these wordlines, the **row decoder** decides which wordline gets activated. Correspondingly, the input fed into the row decoder is a series of bits of the address indicating which wordline to activate (only one wordline can be activated at a time in this manner), as provided by the **row address**.
  * ***N.B.*** The row decoder is therefore a "real decoder," in the sense that it takes a number input and performs a corresponding "output action" (i.e., wordline selection)

<center>
<img src="./assets/15-014.png" width="550">
</center>

There is also an intersecting **bitline** (as in the figure shown above, denoted by magenta vertical line), and recall (cf. Section 4) that a memory cell correspondingly exists at ***each*** intersection of the bitline with the respective wordlines; correspondingly, the wordline itself is therefore the ***connection point*** between the memory cell and the bitline (i.e., via corresponding input bits from the row address, which identify the particular bitline intersection in question).

<center>
<img src="./assets/15-015.png" width="550">
</center>

In general, there are several such bitline-wordlines intersections (as in the figure shown above, which depicts a four-by-four, 16-bit memory). In this example, four bits can output to the ***same*** bitline, and there are four corresponding bits activated by each of the wordlines; therefore, selection of a particular wordline (row) correspondingly outputs four bits from the row address to it.

<center>
<img src="./assets/15-016.png" width="550">
</center>

Generally, bitlines are very long. Recall (cf. Sections 3-5) that the memory cell is either:
  * 1 - A relatively weak static random access memory (SRAM) (in which case it slowly pulls the bitline one way or the other)
    * Given a weak cell, it is undesirable to wait for the particular memory cell to raise the entire bitline one way or the other (i.e., between values `0` and `1`).
  * 2 - A dynamic random access memory (DRAM) (in which case it discharges a relatively small capacitor into this relatively long bitline)
    * Discharging a small capacitor into a long bitline causes a change in the voltage on the bitline, however, this change is relatively small (i.e., negligibly so relative to a "full level" switch from/to `0` or `1`).

For these reasons, the bitlines are typically connected to a device called a **sense amplifier** (as in the figure shown above). The purpose of the sense amplifier is to sense ***small*** changes on the bitline and then to consequently amplify these changes, which in turn facilitates the raising or lowering of the memory cell's bitline-wise voltage.
  * The sense amplifier in turn contains relatively powerful circuitry for each bitline, and is therefore significantly larger than a single row of memory cells, however, only one such sense amplifier is necessary for each corresponding set of bitlines (i.e., as opposed to on a per-bitline/wordline-intersection-memory-cell basis).

<center>
<img src="./assets/15-017.png" width="550">
</center>

The signals that are produced by the sense amplifier (i.e., the "corrected" `1` or `0` bit) are subsequently fed into a storage element called the **row buffer** (as in the figure shown above). The row buffer stores the correct values read from the entire row of memory cells (i.e., four bits, in the case of a four-by-four memory).

<center>
<img src="./assets/15-018.png" width="550">
</center>

The row buffer in turn feeds the latched data to the **column decoder** (as in the figure shown above). The column decoder in turn selects the correct bit among the row-buffer bits using the **column address** (which itself is another part of the data address), thereby outputting a ***single bit***.

Therefore, to build a memory component having more than just one bit of data for a given location, this configuration is simply ***replicated*** accordingly (e.g., two sets will correspondingly output two bits of data given an input row address and column address; and so on).

### 8. Part 2

<center>
<img src="./assets/15-019.png" width="550">
</center>

Consider now how to ***read*** a row of bits (as in the figure shown above). Assuming a dynamic random access memory (DRAM), consider the sequence of bits `1 0 1 1` drained into the corresponding respective bitlines. These values in turn propagate through the downstream elements (i.e., sense amplifier and row buffer). Finally, assume the column address selects the bit `0` for the output.

<center>
<img src="./assets/15-020.png" width="550">
</center>

Recall (cf. Section 3) that dynamic random access memory (DRAM) reads are ***destructive***. Correspondingly, the original bits are ***invalidated*** on read (as in the figure shown above).

<center>
<img src="./assets/15-021.png" width="550">
</center>

Consequently, after the sense amplifier determines the correct value of the bits (and correspondingly exhausting the respective memory cells in the process), it correspondingly ***reverses*** the direction and raises each of the bitlines to their respective original/correct values (as in the figure shown above).

<center>
<img src="./assets/15-022.png" width="650">
</center>

Therefore, **destructive reads** from dynamic random access memory (DRAM) amounts to ***read-then-write*** on a per-memory-cell basis (i.e., it is insufficient to simply "wait long enough" to retrieve the correct value, but rather it is additionally necessary to "wait long enough" to restore the original/correct value in the memory cell as well).
  * Correspondingly, this is one of the reasons that dynamic random access memory (DRAM) is slower than static random access memory (SRAM). Another reason for this disparity is that the memory cell does not pull the bitline as strongly in dynamic random memory access (DRAM), thereby necessitating a longer time for the sense amplifier to determine the appropriate bit values.

Subsequently to this read-then-write approach, the memory cells contain the original/correct values (i.e., `1 0 1 1`) and have been correspondingly **refreshed** (i.e., even if they have been reduced to 90% or so of their original value, they are subsequently restored to the "full" original value on refresh in this manner, thereby permitting subsequent "leak tolerance" prior to a subsequent read-then-write operation).

In this manner, refresh ensures that each row is read periodically. Given a time $T$ (denoting the time for the memory cell to lose the value sufficiently to preclude its subsequent recoverability), then each row must be read-and-written within this time period. Furthermore, we cannot rely on the processor to access ***every*** row of memory in this manner simply for this purpose.
  * In fact, with caches, oftentimes certain rows are accessed more frequently than others by the processor, in which case these particular rows are not refreshed in this manner, but rather they occur as cache hits which are subsequently stored in the cache itself instead (and correspondingly "lapsing" in access time with respect to the memory itself).

To resolve this matter, there is a corresponding **refresh row counter**, which is initialized to `0` and subsequently periodically refreshes the respective rows in turn. Correspondingly, if a given row must be refreshed within some **refresh period** $T$, and given $N$ such rows, then this refresh operation will occur at a ***frequency*** of:

$$
{\frac{T}{N}}
$$

Modern dynamic random access memory (DRAM) memory cells are composed of many such rows, but nevertheless have a refresh period of well under `1 second` (i.e., many such refreshes occur on a per-second basis). In fact, this significantly interferes with what can actually be read-and-written, as during a given refresh, an effective read operation cannot be performed during this time.

### 9. Memory Refresh Quiz and Answers

<center>
<img src="./assets/15-024A.png" width="650">
</center>

Consider a memory array comprised of the following:
  * `4096` rows and `2048` columns
  * a refresh period of `500 μs` per memory cell

Furthermore, assume that the timing for read operations is characterized by the following steps:
  * `4 ns` to select a row
  * `10 ns` for the sense amplifier to get the bit values from the row
  * `2 ns` to place the data in the row buffer
  * `4 ns` for the column decoder's operation
  * `11 ns` to write the data back from the sense amplifier to the memory row
    * ***N.B.*** This occurs effectively in parallel/overlapping with the previously indicated steps (i.e., column decoder operation and write back of the data by the sense amplifier)

How many data (non-refresh) reads per second can this memory-array system support?
  * `31,808,000`

***Explanation***:

One read operation effectively requires $(4 + 10 + 11)\,\mathrm{ns} = 25\,\mathrm{ns}$ (where the `11 ns` interval overlaps with the corresponding $(2 + 4)\,\mathrm{ns} = 6\,\mathrm{ns}$). In principle, this would allow for up to $\left({\frac{1\,\text{read}}{25\,\cancel{\mathrm{ns}}}}\right) \times \left({\frac{10^{9}\,\cancel{\mathrm{ns}}}{1\,\mathrm{s}}}\right) = 4 \times 10^{10}\,\text{reads}/\mathrm{s}$, if ***only*** reads were the necessary operation.

However, there is an additional ***complication*** here: Recall (cf. Section 8) that **refreshes** are also a relevant factor here. Correspondingly, this requires $\left({\frac{1\,\text{refresh}}{500\,\cancel{\mu\mathrm{s}}}}\right) \times \left({\frac{10^{6}\,\cancel{\mu\mathrm{s}}}{1\,\mathrm{s}}}\right) = 2000\,\text{refreshes}/\mathrm{s}$, and each such refresh must be performed on a per-row basis, which in turn requires a corresponding `25 ns` interval (i.e., the same amount for the refresh as for the read operation, since these cannot occur simultaneously). This correspondingly amounts to:

$$
\left(2000\,\text{refreshes}/\mathrm{s}/\cancel{\text{row}}\right) \times (4096\,\cancel{\text{rows}}) = 8.192 \times 10^{9}\,\text{refreshes}/\mathrm{s}
$$

Therefore, this leaves effectively:

$$
40{,}000{,}000\,\text{reads}/\mathrm{s} - 8{,}192{,}000\,\text{refreshes}/\mathrm{s} = 31{,}808{,}000\,\text{non-refresh reads}/\mathrm{s}
$$

### 10. Part 3

<center>
<img src="./assets/15-025.png" width="650">
</center>

So, then, how are ***write*** operations to memory performed?

<center>
<img src="./assets/15-026.png" width="500">
</center>

Consider the case of updating one of the memory cells (as in the figure shown above). The row address selects the corresponding row of the cell (rather than an individual cell); however, an input is supplied to the column decoder (e.g., `1`) targeting the specific memory cell in question.
  * Targeting a specific memory cell in this manner is challenging, as driving the value back into the row can generally impact the *entire* row, not just the particular memory cell in question.

<center>
<img src="./assets/15-027.png" width="500">
</center>

To achieve writing in this manner, instead, the row address first selects the row, and then the bits are read out into the sense amplifier, which in turn passes them down to the row buffer which latches the values (as in the figure shown above).

<center>
<img src="./assets/15-028.png" width="500">
</center>

Subsequently, the write-input value (i.e., `1`) is written into the row buffer, and then the entire set of values is written back into the row (as in the figure shown above).
  * ***N.B.*** The row values have effectively been lost on initial read into the row buffer at this point, so a write back is necessary regardless.

Therefore, as demonstrated here, a ***write*** operation (similarly to a ***read*** operation) entails a ***read-then-write*** operation.

## 11. Fast Page Mode

<center>
<img src="./assets/15-029.png" width="650">
</center>

Recall (cf. Sections 7-10) that dynamic random access memory (DRAM) is slow due to the row-wise operations involved (i.e., selecting the row with the row decoder, getting the bits onto the bitlines, sensing the values of the bitlines, etc. until finally reading the values from the row buffer back to the processor).

However, note that not all dynamic random access memory (DRAM) access operations are necessarily this slow. A technique called **fast-page mode** can be leveraged for this purpose in order to make some of the dynamic random access memory (DRAM) accesses much faster than others.

Note that once the row buffer is populated with the row data, at this point the row buffer can ***retain*** the entire row. Therefore, to read a subsequent bit from the ***same*** row, this obviates the need to repeat the entire upstream sequence accordingly; instead, if these values are simply retained in the row buffer, then a simple update of the corresponding column address can target the other bit(s) in question, thereby reading it out accordingly from the row buffer. This approach is indeed the aforementioned **fast-page mode**.
  * ***N.B.*** This nomenclature is preferred over "fast-row mode," because it is common practice to designate such a wordline-based row as a "page" rather than a "row," and is typically comprised of thousands of bits (however, note that this is unrelated to the "pages" in the context of virtual memory [cf. Lesson 13]); essentially, here, "page" simply is referring to "an entity comprised of *many* bits."

More formally, the ***sequence*** of steps involved in fast-page mode are as follows:
  * 1 - Open a page
    * 1A - Input a row address
    * 1B - Select the corresponding row
    * 1C - Perform sense amplification to determine the outputs of the respective memory cells
    * 1D - Latch the corresponding values into the row buffer
  * 2 - Perform a series of read and/or write operations on the page in question via the corresponding row buffer
  * 3 - Close the page in question to free the corresponding elements in order to allow for subsequent row-wise operations
    * The sense amplifier writes back the values from the row buffer to the page/row

While a *single* (destructive) read and/or write operation entails all of these steps in turn, *multiple* successive read and/or write operations can be performed prior to closing the page (i.e., iteratively performing step 2 per above).
  * Therefore, generally it is advantageous to open a page, perform subsequent read and/or write operations, and only then finally close the page.

## 12. Dynamic Random Access Memory (DRAM) Access Scheduling Quiz and Answers

<center>
<img src="./assets/15-031A.png" width="650">
</center>

Consider a dynamic random access memory (DRAM) characterized by `32` 1-bit arrays, with each array having a size of `16M` bits (i.e., $2^{12}\,\cancel{\text{rows}} \times 2^{12}\,\text{bits}/\cancel{\text{row}}$).

Furthermore, the `24-bit` address is evenly divided into `12` bits apiece for the row address and the column address (as in the figure shown above).
  * ***N.B.*** When processor issues a `24-bit` physical address to access the corresponding `32-bit` memory location, each dynamic random access memory (DRAM) chip is fed the corresponding `24-bit` physical address, with the `32` memory chips collectively constituting a `32-bit` memory. For example, one chip might hold bit number `7` from *all* of the words in the `16M` "megaword" memory.

Assume that cache misses are currently pending for the following (`24-bit`) addresses:

```
F00 F00
E00 F00
F00 E04
E04 F00
E00 E00
F00 123
123 F00
```

Finally, assume the following per-operation times:
  * A page open requires `10 ns`
  * A read from row buffer requires `2 ns`
  * A page close requires `5 ns`

How much time is required to perform these operation on the addresses in question:
  * In the given order?
    * `119 ns`
  * In the best (i.e., optimally reordered) order?
    * `74 ns`

***Explanation***:

Note that each array sees the "same" input address, while providing a different bit for that particular address. Therefore, each array will have the ***same*** sequence of row and column addresses, with each implementing different bits of that particular address.

With respect to the first input address (`F00 F00`), this requires a `10 ns` page open operation, followed by a `2 ns` read operation, and then finally a `5 ns` page close operation.

Since the subsequent input address (`E00 F00`) is on a *different* page, the row address differs. By inspection, this will require an additional $(10 + 2 + 5)\,\mathrm{ns} = 17\,\mathrm{ns}$.

<center>
<img src="./assets/15-032A.png" width="150">
</center>

Proceeding in this manner (as in the figure shown above), it is readily apparent that the total in-order operation time is therefore:

$$
7 \times (17\,\mathrm{ns}) = 119\,\mathrm{ns}
$$

However, observe that there is an inefficiency here imposed by the order due to the occurrence of the rows. This can be improved by grouping common pages together in order to facilitate better fast-page mode accesses with respect to a given page.

<center>
<img src="./assets/15-033A.png" width="150">
</center>

Therefore, an initial access of row `F00` (as in the figure shown above) yields a total operation time of an initial `10 ns` page open followed by three `2 ns` apiece read operations with respect to this row, and then finally a `5 ns` page close operation.

<center>
<img src="./assets/15-034A.png" width="150">
</center>

Subsequently, access of row `E00` (as in the figure shown above) yields a total operation time of an initial `10 ns` page open followed by two `2 ns` apiece read operations with respect to this row, and then finally a `5 ns` page close operation.

<center>
<img src="./assets/15-035A.png" width="150">
</center>

By inspection, the remaining two rows (`E04` and `123`, as in the figure shown above) will require full `17 ns` operation times apiece.

Therefore, with this reordering, the overall operation time is:

$$
[10 + (3 \times 2) + 5] + [10 + (2 \times 2) + 5] + [17] + [17]\,\mathrm{ns} = 74\,\mathrm{ns}
$$

As demonstrated here, such reordering is indeed advantageous when cache misses are sent to memory for retrieval, in order to minimize overall operation time.

## 13. Connecting the Dynamic Random Access Memory (DRAM) to the Processor

<center>
<img src="./assets/15-036.png" width="650">
</center>

Having examined dynamic random access memory (DRAM) in this lesson, now consider how to ***connect*** the dynamic random access memory (DRAM) to the processor (as in the figure shown above).

Initially, the processor propagates its request through the various cache levels (i.e., `L1`, `L2`, and `L3`), with each cache level sending its cache misses and write back requests to each subsequent cache level in turn.
  * Note that the processor and its cache levels are physically packaged as a single physical ***chip***.

Subsequently, the cache misses and write back requests from the last cache (i.e., `L3`) are sent over an external connection, via processor pins connected to what is known as the **front-side bus**.

In order to design the processor chip in a manner which is interoperable with many different memory chips, rather than designing the front-side bus itself (i.e., specifying the row address, column address, etc. with respect to the external memory chip), instead a **memory controller** chip is used to manage this interoperability.

The memory controller in turn has **memory channels** which connect the processor output from the memory controller to the respective **dynamic random access memory (DRAM) modules**.
  * These channels in turn perform the various operations (i.e., open a row, send/receive data, close a row, open another row, etc.).

Accordingly, the memory latency observed by the cache (i.e., `L3`) entails all of these downstream operations accordingly (i.e., sending the request over the front-side bus, processing the request by the memory controller, performing the per-memory-module operations for memory-data access, and then relaying the data back to the cache over the reverse path). All of this collectively contributes a non-trivial fraction to the overall memory latency.
  * ***N.B.*** There is also additional variation imposed by the channel-wise speeds/frequencies on both ends of the memory controller, which in general may not be uniform.

More recent processor chips integrate the memory controller into a ***single*** chip with the processor chip itself (as denoted by red box in the figure shown above), thereby obviating the need for the front-side bus (which is instead replaced by corresponding on-chip direct wiring) and reducing the bandwidth accordingly.
  * ***N.B.*** Impressively, the total size of such a chip is on the order of $2 \times 2\,\mathrm{cm}^2$.

With such an "integrated chip," the requests can be sent directly through the memory channels to the corresponding dynamic random access memory (DRAM) modules, thereby reducing overall latency accordingly (a corresponding improvement of around 10-30% in practice). However, the corresponding ***cost*** with this configuration is that now the processor chip itself is more tightly coupled to a specific type of dynamic random access memory (DRAM) module, thereby necessitating a relatively high degree of ***standardization*** among these memory modules. Accordingly, the corresponding protocols have indeed increasingly standardized accordingly in tandem with this trend, ultimately a "useful concession" (i.e., at the expense of relatively higher interoperability/flexibility) to improve memory access time.

## 14. Lesson Outro

This lesson has described the difference between dynamic random access memory (DRAM) and static dynamic random access memory (SRAM), including how they work and where/when to use each of them.

The next lesson will discuss disk drives, which have an even lower cost per bit but are correspondingly much slower.
