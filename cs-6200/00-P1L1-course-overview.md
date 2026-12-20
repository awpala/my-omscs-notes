# P1L1: Course Overview

## 1. Introduction

<center>
<img src="./assets/P01L01-001.png" width="350">
</center>

The instructor for this course (*Graduate Introduction to Operating Systems*) is **Ada Gavrilovska**, who has been a member of the research faculty at Georgia Tech since 2004, upon completing her Ph.D. at Georgia Tech.

In this capacity, she has participated in and led a number of research projects in the area of **systems**, particularly those related to operating systems, virtualization, and other aspects of system software.

With respect to teaching, the instructor has taught this particular course over a dozen times at Georgia Tech. Over the years, the course has evolved to reflect both changes in the underlying technology and changes in the interests and backgrounds of the students taking the course. Additionally, she has taught *Advanced Operating Systems* and a special topics course on *High-Performance Communication*.

***Reference***: For additional information regarding the instructor, a link to her website is provided in the instructor notes.

## 2. Why Should I Take This Course?

<center>
<img src="./assets/P01L01-002.png" width="350">
</center>

To understand the motivation for offering this course, consider that most Master's and Ph.D. students at Georgia Tech either wish to take or are required to take **CS 6210 (Advanced Operating Systems)**. As the name suggests, the material covered in that course presupposes some familiarity with operating systems, in order to proceed with the discussion of more *advanced* topics.

However, over the years, the population of graduate students at Georgia Tech has become increasingly diverse. Consequently, with respect to the preparation of students entering CS 6210, there are a couple of considerations:
  * Some students have had no formal training in operating systems, and therefore may never have been exposed to some of the introductory material assumed in CS 6210.
  * Even for those students who have had such training, it may have been a number of years since they last encountered this material.

It is in order to address this gap that *Graduate Introduction to Operating Systems* is offered, i.e., to teach the **fundamentals of operating systems** for the first time to the former group of students, and to provide a review of these fundamentals for the latter group.

As a metric for determining whether this objective has been met, upon completing this course, one should be able to answer ***every*** question on the diagnostic test associated with CS 6210.

## 3. Course Overview

<center>
<img src="./assets/P01L01-003.png" width="650">
</center>

The **learning goals** of this course can be summarized in terms of the following questions:
  * **What** are operating systems?
  * **Why** are operating systems needed?
  * **How** are operating systems designed and implemented?

In particular, in answering the latter question, it will be necessary to identify the key mechanisms and abstractions that an operating system must support in order to provide the requisite functionality.

<center>
<img src="./assets/P01L01-004.png" width="650">
</center>

Consider now the specific types of **functionality** provided by an operating system. For several of these, the course will examine in depth the design and implementation of the corresponding **abstractions**, **mechanisms**, and **policies**.
  * Processes and process management
  * Threads and concurrency, and more generally the challenges associated with multithreading
  * Management of the underlying hardware resources (in particular, the CPU and memory)
  * Operating system services for communication and I/O, including file I/O
  * Operating system support for distributed services, including remote procedure calls (RPCs), distributed file systems, and distributed shared memory

Finally, the course will briefly survey the types of system software commonly encountered in datacenter and cloud computing environments.

## 4. Theory and Practice

<center>
<img src="./assets/P01L01-005.png" width="650">
</center>

In order to better understand and appreciate the *internals* of an operating system, the theoretical component of this course will be supplemented with a practical component, consisting of a sequence of **programming projects**.

In particular, the intent of these projects is to gain hands-on experience with operating systems in the following respects:
  * In developing **multithreaded** programs, one is confronted with the issues of concurrency and synchronization discussed in the theoretical portion of the course.
  * Even when considering only a **single node** (e.g., a server machine), there may be multiple processes executing on that node. The projects will require the use of operating system services to support the interaction among these processes (e.g., inter-process communication).
  * Looking beyond a single node, it will also be necessary to prototype **distributed** (i.e., multi-node) services, using some of the mechanisms supported at the operating system level (e.g., remote procedure calls).

Finally, a key consideration in the design and implementation of any operating system is the **performance** that it can deliver. Accordingly, the projects will also involve designing and carrying out experimental evaluations. Ideally, the results of these experiments will provide insight into the behavior of the operating system, thereby permitting a better understanding of its performance capabilities, the overheads incurred in providing its services, its limitations, etc.

***N.B.*** Each of the projects requires programming in **C** in a **Linux** environment, making use of standard libraries available in Linux (e.g., Pthreads for multithreaded programming).

## 5. Course Materials

<center>
<img src="./assets/P01L01-006.png" width="650">
</center>

For the theoretical component of the course, there is no *required* textbook. However, it is recommended to have access to a good operating systems textbook as an additional reference. There are a number of alternatives available, including texts for which the entire contents are freely available online.

Some of the instructor's recommended **textbooks** are shown in the figure above.
  * Silberschatz et al., *Operating System Concepts* and *Operating System Concepts Essentials*. These are often referred to as the "dinosaur books" (cf. the covers shown above). The former provides a more detailed treatment of the material, while the latter is an abbreviated version.
  * Tanenbaum, *Modern Operating Systems*. The instructor contributed to the chapter in this text discussing Linux as a case study.

For these texts, there are also a number of resources available online (e.g., slides corresponding to the individual chapters, portions of the text available free of charge, and relatively inexpensive Kindle editions available for rental).

An additional text, *Operating Systems: Three Easy Pieces*, by Andrea and Remzi Arpaci-Dusseau, is freely available online. In particular, the coverage of operating systems topics in this text corresponds fairly closely to the material covered in this course.

<center>
<img src="./assets/P01L01-007.png" width="650">
</center>

For certain lectures, specific references will be provided from which the lecture material is drawn. For the most part, these will be **research papers**. Although some of these papers are quite old, they nevertheless represent seminal works in computer science.

Less frequently, these references will include tutorials, manuals pertaining to specific operating systems technologies, or surveys of the available technologies. Links to these resources will be provided in the instructor notes or on the course wiki.

<center>
<img src="./assets/P01L01-008.png" width="650">
</center>

Recall that the programming assignments require the development of multithreaded programs in C in a Linux environment. There are a number of resources available online both for C programming in general and for the use of specific threading libraries (e.g., Pthreads). Links to pertinent **programming resources** will be provided with the assignments.

## 6. Course Policies

<center>
<img src="./assets/P01L01-009.png" width="350">
</center>

The online **course wiki** contains the syllabus, the schedules for both the lectures and the projects, and links to various resources useful in the course. Additionally, the wiki specifies the grading criteria and other policies applicable to the course.

<center>
<img src="./assets/P01L01-010.png" width="350">
</center>

The **grading policy** described in the lecture divides the grade roughly between the theoretical and practical components of the course. The theoretical component is evaluated via two exams (a midterm and a final), while the practical component is evaluated via the programming assignments.

| Component | Percentage of Grade |
| :--- | :---: |
| Midterm | `25%` |
| Final (non-cumulative) | `30%` |
| Programming projects | `40%` |
| Class participation | `5%` |

Given that the course is offered online, how is **class participation** assessed? In part, this is determined by participation in Piazza (i.e., the online discussion forum for the course), both in terms of how well one answers questions posted by other students and how frequently one raises interesting and useful topics for discussion. Additionally, performance on the quizzes incorporated into the lessons on the Udacity platform contributes to the participation grade.

Grades can be monitored via T-Square.

<center>
<img src="./assets/P01L01-011.png" width="350">
</center>

The **exams** are to be taken *individually*, and are both closed-book and closed-notes. To ensure academic honesty in administering the examinations online, the course uses an online proctoring service (ProctorU).

***N.B.*** Georgia Tech has since moved from ProctorU to Honorlock, as well as migrating off of Udacity to Canvas and Ed Stem. Therefore, some of this introductory lecture content may be inconsistent with current course offerings.

<center>
<img src="./assets/P01L01-012.png" width="350">
</center>

For the **programming projects**, students may work in teams. Across teams, students may discuss their approaches to the design and implementation of a project at a high level. These discussions should take place via Piazza, so that both the course staff and other students can provide assistance.

***N.B.*** The sharing of code, experimental results, or text written for the final report is *not* permitted across teams.

## 7. Visual Metaphor

<center>
<img src="./assets/P01L01-013.png" width="650">
</center>

The wooden blocks on the instructor's desk (borrowed from her daughter) will be used throughout the course to illustrate some of the more complex concepts pertaining to operating systems. In particular, each lesson will draw on a **visual metaphor** involving toys and a toy shop.

<center>
<img src="./assets/P01L01-014.png" width="650">
</center>

To illustrate how this analogy will be used, consider the tools, workspaces, and storage areas available in a toy shop, and all of the toys being produced using these resources. Central to the analogy is the role of the **toy shop manager**, who oversees all of the activities taking place in the shop.

| Toy Shop | Computing System |
| :---: | :---: |
| Toy shop, including its tools, workspaces, and storage areas | Underlying computer hardware |
| Toys being produced in the shop | Processes and applications executing on the hardware |
| Toy shop manager overseeing the production of the toys | Operating system |
