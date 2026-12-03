# Computer-Science-Fundamentals

## **Operating Systems**

We'll start with Operating Systems (OS).

An Operating System is one of the core foundations of computer science. It helps you understand how programs execute, how memory works, how processes communicate, and how computers manage resources.

These concepts also help you understand browser behavior and JavaScript execution.

### **What is an Operating System?**

An Operating System is system software that manages computer hardware and provides services to applications.

Examples:

**Windows**

**macOS**

**Linux**

**Android**

When you open VS Code, run a browser, or execute a Node.js program, the operating system helps manage the resources those applications need.

### **Why do we need an Operating System?**

Consider your computer running these applications simultaneously:

- VS Code
- Chrome
- Spotify
- A terminal running your Vue application

Each application needs CPU time, memory, storage access, and sometimes network access.

The operating system coordinates these resources.

Its main responsibilities include:

| Responsibility     | What it does                    |
| ------------------ | ------------------------------- |
| Process management | Runs and manages programs       |
| Memory management  | Allocates and tracks RAM        |
| File management    | Organizes files and folders     |
| Device management  | Controls hardware devices       |
| Security           | Controls access and permissions |
| Networking         | Supports network communication  |

### **How does an Operating System work?**

Think of the interaction as several layers.

**Applications**

Chrome, VS Code, games, Node.js

**Operating System**

Manages processes, memory, files and devices

**Hardware**

CPU, RAM, SSD, keyboard, display and network card

Applications usually request services through operating-system interfaces. The OS manages access to hardware and resources.

### **What is the Kernel?**

The kernel is the central component of an operating system.

It manages important system resources and provides low-level services.

Its responsibilities include:

- CPU scheduling
- Memory management
- Process management
- Device communication
- Handling system calls

For example, when an application needs to read a file, it requests the operating system to perform the operation. The kernel helps coordinate access to the storage device.

**Important distinction:**

- Operating System: The complete system software environment.
- Kernel: The core component responsible for managing system resources.

### **What is User Mode and Kernel Mode?**

Modern operating systems separate application execution from privileged system operations.

**User Mode**

Applications such as Chrome, VS Code, and Node.js normally execute in user mode.

They have restricted access to hardware and protected system resources.

**Kernel Mode**

The kernel executes in kernel mode.

It has privileged access to system resources and hardware.

Why separate them?

Imagine a browser application containing a bug. If ordinary application code had unrestricted hardware access, the consequences could be serious.

User mode provides isolation and limits what an application can do directly.

| User Mode                               | Kernel Mode                                  |
| --------------------------------------- | -------------------------------------------- |
| Runs ordinary applications              | Runs kernel code                             |
| Restricted privileges                   | Privileged access                            |
| Application failures are often isolated | Kernel failures can affect the entire system |
| Requests OS services                    | Provides OS services                         |

### **What is a System Call?**

A system call is a controlled way for an application to request a service from the operating system kernel.

Examples include:

- Opening a file
- Reading data
- Creating a process
- Allocating certain resources
- Communicating through sockets

Consider this simplified example:

```
const fs = require("fs");

const data = fs.readFileSync("employee.txt", "utf8");

console.log(data);
```

Your JavaScript code calls Node.js's file-system API.

Node.js uses operating-system facilities to access the file. The exact implementation depends on the platform and API.

The general flow is:

JavaScript application

Node.js file-system API

Operating-system interface / system call

Storage device

The key point: applications don't normally access hardware directly. They request services through controlled interfaces.

### **Interview questions with answers**

**What is an Operating System?**

System software that manages hardware resources and provides services to applications.

**What is a kernel?**

The core component of an OS. It manages resources such as CPU, memory, processes, and devices.

**Why do operating systems use User Mode and Kernel Mode?**

To protect the system by restricting ordinary applications from performing privileged operations directly.

**What is a system call?**

A mechanism through which an application requests a service from the operating-system kernel.

**Can an application directly access hardware?**

Ordinary applications generally use OS-managed interfaces and drivers rather than accessing hardware directly.

**Is Linux an operating system or a kernel?**

Strictly speaking, Linux is a kernel. Linux-based distributions such as Ubuntu combine it with other system software to provide a complete operating system.

### **Check your understanding**

| Term        | Remember this                         |
| ----------- | ------------------------------------- |
| OS          | Manages the computer's resources      |
| Kernel      | Core of the OS                        |
| User Mode   | Restricted application execution      |
| Kernel Mode | Privileged execution                  |
| System Call | Application request for an OS service |

## **Operating Systems: Processes and Threads**

This is one of the most important Operating Systems topics for software engineering interviews.

Before understanding processes and threads, you need to understand one distinction:

A program is not the same as a process.

### **What is a Program?**

A program is a set of instructions written to perform a task.

For example:

- Google Chrome
- VS Code
- Calculator
- Your Vue application

A program exists as code stored on a storage device.

It does not need to be running.

### **What is a Process?**

A process is a program currently being executed.

When you open Chrome, the operating system starts a process to execute it.

A process has its own resources, including:

- Memory space
- Process ID (PID)
- Execution state
- Resources such as open files
- One or more threads

Example:

You have Chrome installed on your computer.

- Chrome installed on your SSD = Program.
- Chrome currently running = Process.

**Program**

Chrome application stored on disk

Operating system starts execution

**Process**

Chrome running in memory

### **What happens when you open an application?**

Let's say you double-click VS Code.

The general process is:

- The OS loads the required program code and resources.
- It creates a process.
- It assigns a process ID.
- It establishes the process's memory space and execution environment.
- It starts one or more threads.
- The CPU executes the scheduled threads.

The operating system manages the process throughout its lifetime.

### **What is a Process ID?**

Every process has an identifier called a PID.

For example, your computer might show:

| Application | PID  |
| ----------- | ---- |
| Chrome      | 4120 |
| VS Code     | 5280 |
| Node.js     | 6340 |

These are example values, not actual process IDs from your computer.

On Windows, open PowerShell and run:

```
Get-Process
```

To find Node.js processes:

```
Get-Process node
```

You will see running processes and their IDs.

### **What is a Thread?**

A thread is the smallest unit of execution that the operating system schedules on a CPU.

A process can contain multiple threads.

For example, a browser needs to handle many activities:

- Running JavaScript
- Responding to user interactions
- Performing background work
- Handling network operations
- Rendering page content

Browsers use multiple processes and threads to manage these activities.

Each thread has its own execution state, stack, and CPU register state. Threads within the same process share resources such as the process's memory space.

### **Process vs Thread**

This distinction is frequently asked in interviews.

| Process                                            | Thread                                     |
| -------------------------------------------------- | ------------------------------------------ |
| An executing program                               | An execution unit within a process         |
| Has its own virtual address space                  | Shares the process's address space         |
| Has its own process resources                      | Shares many process resources              |
| Creation and context switching generally cost more | Generally lighter than processes           |
| Communicates using IPC mechanisms                  | Communicates through shared process memory |

Important: Threads have their own stacks. They do not each get a separate process memory space.

### **Visualize the relationship**

**Process A: Chrome**

Thread 1

Thread 2

Thread 3

Threads share process resources and address space.

**Process B: VS Code**

Thread 1

Thread 2

Separate process with its own address space.

### **What is Multitasking?**

Multitasking means the operating system manages multiple tasks so they make progress during overlapping periods.

For example, you can:

- Download a file.
- Play music.
- Write code in VS Code.
- Browse the internet.

The OS schedules CPU time among runnable threads.

### **What is Context Switching?**

A CPU core executes a thread for some period of time.

When the OS switches the CPU from one thread to another, it performs a context switch.

The OS saves the execution state of the current thread and restores the state of the next thread.

Example:

```
CPU Core 1

Thread A → Thread B → Thread C → Thread A
```

The CPU switches between threads.

Context switching has overhead because the CPU and OS need to save and restore execution state. It does not perform useful application work during the switching itself.

### **What is Parallelism vs Concurrency?**

These terms are related but different.

Concurrency means multiple tasks make progress over overlapping periods.

Parallelism means multiple tasks execute at the same instant on different processing units.

**Concurrency**

Tasks take turns making progress on one CPU core.

Task A

Task B

**Parallelism**

Tasks execute simultaneously on separate CPU cores.

Core 1

Core 2

A computer with multiple CPU cores supports true parallel execution of tasks.

A single core can still support concurrency by switching between tasks.

### **How does this relate to JavaScript?**

JavaScript is often described as single-threaded, especially when discussing its main execution thread in a browser.

For example:

```
console.log("Start");

setTimeout(() => {
  console.log("Timer");
}, 1000);

console.log("End");
```

Output:

```
Start
End
Timer
```

Why?

- JavaScript executes the synchronous statements on its main thread.
- `setTimeout` schedules a callback.
- The timer mechanism is managed by the browser or runtime.
- Once the callback is ready and the call stack is available, the callback executes.

JavaScript also supports workers for executing JavaScript in separate threads. Node.js has worker threads too.

We will study the JavaScript event loop separately when we cover browser and runtime internals.

### **Interview questions with answers**

**What is the difference between a program and a process?**

A program is stored instructions. A process is an instance of a program in execution.

**Can one process have multiple threads?**

Yes. A process can contain one or more threads.

**Do threads share memory?**

Threads within the same process share the process's address space and many resources. Each thread has its own stack and execution state.

**What is context switching?**

The process of saving one thread's execution state and restoring another's so the CPU can switch execution.

**What is the difference between concurrency and parallelism?**

Concurrency means tasks make progress during overlapping periods. Parallelism means tasks execute simultaneously.

**Can JavaScript run on multiple threads?**

Yes. Its main execution environment is commonly single-threaded, but Web Workers and Node.js worker threads support additional JavaScript execution threads.

**What happens if one thread crashes?**

It depends on the type of failure. A failure isolated to one thread might be handled by the application, but an unhandled fatal error or memory corruption can terminate the entire process.

### **Key concepts to retain**

| Concept           | Meaning                                 |
| ----------------- | --------------------------------------- |
| Program           | Instructions stored on disk             |
| Process           | Program in execution                    |
| Thread            | Unit of execution within a process      |
| PID               | Process identifier                      |
| Multitasking      | Managing multiple tasks                 |
| Context switching | Switching CPU execution between threads |
| Concurrency       | Overlapping task progress               |
| Parallelism       | Simultaneous execution                  |

## **Operating Systems: Process States and CPU Scheduling**

We've learned what processes and threads are. Now let's understand how the operating system manages their execution.

Two important questions:

- What happens to a process during its lifetime?
- How does the CPU decide which process runs next?

### **Process life cycle**

A process does not execute continuously from beginning to end.

It moves through different states.

The standard five-state process model contains:

| State             | Meaning                               |
| ----------------- | ------------------------------------- |
| New               | Process is being created              |
| Ready             | Waiting for CPU time                  |
| Running           | Currently executing on the CPU        |
| Waiting / Blocked | Waiting for an event or I/O operation |
| Terminated        | Execution has finished                |

### **Process state diagram**

**New**

**Ready**

**Running**

**Waiting**

Waiting for I/O or an eventEvent completesReturns to Ready

**Terminated**

Process finishes

The diagram shows the main transitions. A running process can return to Ready when its time slice expires or it gets preempted. It can enter Waiting when it needs an event such as I/O completion.

### **Understand each state with an example**

Suppose you open a Node.js application.

New:

The operating system creates the process.

Ready:

The process is prepared to execute but waits for CPU time.

Running:

The CPU executes its instructions.

Waiting:

The application waits for an operation, such as reading data from a file.

Ready again:

The required operation completes. The process becomes eligible for CPU scheduling again.

Terminated:

The process finishes or exits.

Important distinction:

A process waiting for CPU time is Ready.

A process waiting for an external event or I/O completion is Waiting.

### **What is CPU Scheduling?**

CPU scheduling is the operating system's method of selecting which ready process or thread gets CPU time.

Suppose three processes are ready:

| Process | CPU burst time |
| ------- | -------------- |
| P1      | 5 ms           |
| P2      | 3 ms           |
| P3      | 2 ms           |

The CPU cannot execute all three on one core at the same instant.

The scheduler decides the execution order.

### **What is a CPU Burst?**

A CPU burst is a period during which a process executes on the CPU before it blocks, yields, or gets preempted.

A process might alternate between:

- CPU bursts, where it executes instructions.
- I/O waits, where it waits for an operation.

This distinction helps explain why scheduling algorithms exist.

### **Important CPU Scheduling Algorithms**

We'll study the main algorithms used in Operating Systems interviews.

#### **First Come, First Served (FCFS)**

The process that arrives first executes first.

Suppose the arrival order is:

P1 → P2 → P3

Burst times:

| Process | Burst |
| ------- | ----- |
| P1      | 5 ms  |
| P2      | 3 ms  |
| P3      | 2 ms  |

Execution:

```
0       5       8      10
|  P1   |  P2   |  P3  |
```

Waiting times:

| Process | Waiting time |
| ------- | ------------ |
| P1      | 0 ms         |
| P2      | 5 ms         |
| P3      | 8 ms         |

Average waiting time:

(0+5+8)/3 = 4.33 ms

Advantage:

- Simple to implement.

Disadvantage:

- A long process at the beginning delays shorter processes.

This is known as the convoy effect.

#### **Shortest Job First (SJF)**

The process with the shortest CPU burst executes first.

Assume all processes arrive at time zero.

| Process | Burst |
| ------- | ----- |
| P1      | 5 ms  |
| P2      | 3 ms  |
| P3      | 2 ms  |

Execution order:

P3 → P2 → P1

```
0      2       5          10
|  P3  |  P2   |    P1     |
```

Waiting times:

| Process | Waiting time |
| ------- | ------------ |
| P1      | 5 ms         |
| P2      | 2 ms         |
| P3      | 0 ms         |

Average waiting time:

(5+2+0)/3 = 2.33 ms

SJF minimizes average waiting time when burst times are known and all jobs are available together.

Disadvantage:

- Long processes might wait for a long time if short processes keep arriving.

#### **Shortest Remaining Time First (SRTF)**

This is the preemptive version of SJF.

Preemptive means the OS can interrupt a running process and give the CPU to another process.

Example:

| Process | Arrival time | Burst time |
| ------- | ------------ | ---------- |
| P1      | 0 ms         | 7 ms       |
| P2      | 2 ms         | 4 ms       |
| P3      | 4 ms         | 1 ms       |

At time zero, P1 starts.

At time two, P2 arrives. P1 has 5 ms remaining, while P2 needs 4 ms. The scheduler switches to P2.

At time four, P3 arrives. P2 has 2 ms remaining, while P3 needs 1 ms. The scheduler switches to P3.

Execution:

```
0       2       4   5       7          12
|  P1   |  P2   |P3 |  P2   |    P1     |
```

This illustrates preemption based on remaining burst time.

#### **Round Robin (RR)**

Round Robin gives each process a fixed CPU time called a time quantum.

Suppose the time quantum is 2 ms.

| Process | Burst |
| ------- | ----- |
| P1      | 5 ms  |
| P2      | 3 ms  |
| P3      | 2 ms  |

Execution:

```
0   2   4   6   8   9   10
|P1 |P2 |P3 |P1 |P2 |P1 |
```

Explanation:

- P1 executes for 2 ms. It has 3 ms remaining.
- P2 executes for 2 ms. It has 1 ms remaining.
- P3 executes for 2 ms and finishes.
- P1 executes for 2 ms. It has 1 ms remaining.
- P2 executes for 1 ms and finishes.
- P1 executes for 1 ms and finishes.

Advantages:

- Gives processes regular opportunities to execute.
- Useful for interactive, time-sharing systems.

Disadvantage:

- A very small quantum causes frequent context switching.
- A very large quantum makes it behave more like FCFS.

#### **Priority Scheduling**

Every process receives a priority.

The scheduler selects the highest-priority ready process.

Example:

| Process | Priority |
| ------- | -------- |
| P1      | 3        |
| P2      | 1        |
| P3      | 2        |

Assuming a smaller number means higher priority:

P2 → P3 → P1

A disadvantage is starvation.

Starvation occurs when a low-priority process keeps waiting because higher-priority processes continually get selected.

A common solution is aging. The OS gradually increases the priority of processes that have waited for a long time.

### **Compare the scheduling algorithms**

| Algorithm   | Selection rule          | Preemptive? |
| ----------- | ----------------------- | ----------- |
| FCFS        | Arrival order           | No          |
| SJF         | Shortest burst          | No          |
| SRTF        | Shortest remaining time | Yes         |
| Round Robin | Fixed time quantum      | Yes         |
| Priority    | Highest priority        | Either      |

### **Important scheduling terms**

Waiting time: Total time a process spends in the Ready queue.

Turnaround time: Total time from process arrival until completion.

Turnaround = Completion - Arrival 

Response time: Time from arrival until the process first gets CPU time.

Response = First CPU Start - Arrival 

These are different measurements. Do not confuse them in interviews.

### **Interview questions with answers**

**What is the difference between Ready and Waiting states?**

Ready means a process is waiting for CPU time. Waiting means it is waiting for an event or operation to complete.

**What is preemptive scheduling?**

The scheduler can interrupt a running process and allocate CPU time to another process.

**Which scheduling algorithm uses a time quantum?**

Round Robin.

**What is starvation?**

A process waits indefinitely because other processes continually receive priority.

**What is aging?**

A technique that gradually increases the priority of waiting processes to reduce starvation.

**What is the convoy effect?**

A long process delays multiple shorter processes in FCFS scheduling.

**Which algorithm minimizes average waiting time under the usual SJF assumptions?**

Shortest Job First, when all processes are available together and their CPU burst times are known.

### **Key concepts to retain**

- A process moves between New, Ready, Running, Waiting, and Terminated.
- The CPU scheduler selects a ready process or thread.
- FCFS uses arrival order.
- SJF selects the shortest CPU burst.
- SRTF selects the shortest remaining burst and supports preemption.
- Round Robin uses a time quantum.
- Priority scheduling selects based on priority.
- Aging helps prevent starvation.

## **Operating Systems: Process Synchronization**

Now we'll study how multiple processes or threads safely access shared resources.

This topic is important because concurrent execution introduces problems such as race conditions, data corruption, and deadlocks.

### **What is Process Synchronization?**

Process synchronization is the coordination of multiple processes or threads when they access shared resources.

Consider a bank account.

Your account balance is ₹10,000.

Two transactions happen at nearly the same time:

- Transaction A withdraws ₹2,000.
- Transaction B withdraws ₹3,000.

The expected balance is ₹5,000.

But what happens if both transactions read the balance before either one updates it?

Both might read ₹10,000.

- Transaction A calculates ₹8,000.
- Transaction B calculates ₹7,000.
- Transaction A writes ₹8,000.
- Transaction B writes ₹7,000.

Final balance: ₹7,000.

The correct balance should be ₹5,000.

This is a synchronization problem.

### **What is a Race Condition?**

A race condition occurs when the result of a program depends on the timing or order of concurrent operations.

Example:

```
let balance = 10000;

function withdraw(amount) {
  const currentBalance = balance;

  const updatedBalance = currentBalance - amount;

  balance = updatedBalance;
}
```

If two operations execute concurrently with overlapping reads and writes, one update might overwrite the other.

Important: Ordinary synchronous JavaScript on a single thread does not interleave these statements with another JavaScript callback. This example illustrates the general concurrency problem found in multithreaded systems.

### **What is a Critical Section?**

A critical section is a part of a program that accesses shared data or resources and must be protected from unsafe concurrent access.

Example:

```
Read shared balance
        ↓
Calculate new balance
        ↓
Write updated balance
```

These operations form one logical transaction.

We need to prevent conflicting operations from modifying the balance simultaneously.

### **What is Mutual Exclusion?**

Mutual exclusion means only one thread or process at a time is allowed to access a protected critical section.

For example:

- Thread A enters the critical section.
- Thread B must wait.
- Thread A exits.
- Thread B enters.

This prevents overlapping access to the protected resource.

### **What is a Mutex?**

Mutex stands for Mutual Exclusion.

A mutex is a synchronization mechanism that allows only one thread at a time to hold a lock.

Think of a shared printer.

If one person is using it, another person waits until the printer becomes available.

Basic flow:

Thread A requests lock

**Lock acquired**

Execute critical section

Release lock

Thread B gets access

The lock must be released after the critical section, including when an error occurs. Otherwise, other threads might wait indefinitely.

### **What is a Semaphore?**

A semaphore is a synchronization mechanism that manages access to a resource using a counter.

Unlike a basic mutex, a semaphore allows a limited number of threads to access a resource at the same time.

Example:

Suppose a server has three available database connections.

The semaphore starts with a count of 3.

- Thread A acquires one connection. Count becomes 2.
- Thread B acquires one connection. Count becomes 1.
- Thread C acquires one connection. Count becomes 0.
- Thread D must wait.
- When a thread releases a connection, the count increases and another waiting thread gets access.

**Semaphore with three available resources**

Connection 1

Connection 2

Connection 3

**Available connections**

# **3**

### **Mutex vs Semaphore**

| Mutex                             | Semaphore                                   |
| --------------------------------- | ------------------------------------------- |
| Provides mutual exclusion         | Controls access to a resource pool          |
| Usually allows one holder         | Allows a configured number of holders       |
| Has ownership semantics           | Generally has no ownership requirement      |
| Used to protect critical sections | Used for resource counting and coordination |

A binary semaphore has a count of 0 or 1, but it is not automatically identical to a mutex because ownership rules differ.

### **What is a Deadlock?**

A deadlock occurs when two or more processes wait indefinitely for resources held by one another.

Example:

- Thread A holds Resource 1 and waits for Resource 2.
- Thread B holds Resource 2 and waits for Resource 1.
- Neither thread releases its resource.

**Thread A**

Holds Resource 1Waiting for Resource 2

**Thread B**

Holds Resource 2Waiting for Resource 1

Deadlock

Neither thread can proceed.

### **Four necessary conditions for Deadlock**

All four conditions must exist simultaneously for a deadlock to occur in the classical model.

| Condition        | Meaning                                                  |
| ---------------- | -------------------------------------------------------- |
| Mutual Exclusion | A resource can be held by only one process at a time     |
| Hold and Wait    | A process holds one resource while waiting for another   |
| No Preemption    | Resources cannot be forcibly taken away                  |
| Circular Wait    | Processes form a circular chain of resource dependencies |

Remember these four conditions. They are frequently tested in interviews.

### **How do we prevent Deadlocks?**

We prevent deadlocks by breaking at least one of the four necessary conditions.

Common techniques:

- Request all required resources together where practical.
- Release held resources before requesting additional ones.
- Establish a fixed resource-locking order.
- Use timeouts and retry strategies where appropriate.

For example, if every thread acquires Resource 1 before Resource 2, circular waiting between those two resources is avoided.

### **What is a Starvation vs Deadlock?**

These terms are different.

| Starvation                                                     | Deadlock                                 |
| -------------------------------------------------------------- | ---------------------------------------- |
| A process waits indefinitely due to unfair resource allocation | Processes wait on one another in a cycle |
| Other processes continue executing                             | The deadlocked processes cannot proceed  |
| Aging can help                                                 | Breaking a deadlock condition helps      |

### **Interview questions with answers**

**What is a race condition?**

A race condition occurs when concurrent operations access shared data and the result depends on their execution timing or order.

**What is a critical section?**

A section of code that accesses shared resources and needs synchronization to avoid unsafe concurrent access.

**What is mutual exclusion?**

A guarantee that only one thread or process at a time enters a protected critical section.

**What is a mutex?**

A locking mechanism that provides exclusive access to a shared resource.

**What is a semaphore?**

A synchronization mechanism using a counter to control access to a limited number of resources.

**Can a semaphore allow multiple threads at once?**

Yes. A counting semaphore allows up to its configured number of concurrent acquisitions.

**What are the four necessary conditions for deadlock?**

Mutual exclusion, hold and wait, no preemption, and circular wait.

**How do you prevent deadlocks?**

Break at least one necessary condition, for example by enforcing a consistent resource-locking order.

**What is the difference between starvation and deadlock?**

Starvation means a process keeps waiting because it doesn't receive resources. Deadlock means processes are stuck waiting for resources held by one another.

### **Practical connection to JavaScript**

JavaScript applications also need synchronization concepts when they use workers, shared memory, or external resources.

For example, JavaScript's `SharedArrayBuffer` and `Atomics` APIs support safe coordination of certain shared-memory operations across workers.

You don't need to implement a mutex in ordinary Vue components. But understanding these concepts helps you reason about concurrent systems.

### **Key concepts to retain**

- Race condition: Result depends on execution timing.
- Critical section: Code that accesses shared resources.
- Mutex: Exclusive lock.
- Semaphore: Controls access using a counter.
- Deadlock: Processes wait indefinitely for one another.
- Starvation: A process is continually denied resources.

## **Operating Systems: Memory Management**

Memory management is one of the most important Operating Systems topics.

Every application needs memory to store instructions, variables, objects, and temporary data while it runs.

The operating system manages how applications use the computer's memory.

Let's understand this from the beginning.

### **What is Memory?**

Memory stores data and instructions needed by a computer.

Your computer has different types of memory.

| Memory    | Purpose                                   | Speed     |
| --------- | ----------------------------------------- | --------- |
| Registers | Store CPU's immediate working data        | Fastest   |
| Cache     | Stores frequently needed data             | Very fast |
| RAM       | Holds active programs and data            | Fast      |
| SSD/HDD   | Stores files and applications permanently | Slower    |

Important distinction:

- RAM is temporary working memory.
- SSD and HDD provide persistent storage.
- Data in RAM is generally lost when power is removed.
- Files saved on an SSD remain after shutdown.

### **What is RAM?**

RAM stands for Random Access Memory.

When you open VS Code, the operating system loads the required program code and data into memory.

For example, suppose your computer has 16 GB RAM.

You open:

| Application        | Example memory usage |
| ------------------ | -------------------- |
| Windows            | 4 GB                 |
| Chrome             | 3 GB                 |
| VS Code            | 1 GB                 |
| Other applications | 2 GB                 |
| Available          | 6 GB                 |

These are illustrative figures.

As you open more applications, available RAM decreases.

The operating system manages memory allocation and may reclaim memory or use virtual memory when physical RAM becomes constrained.

### **What is Virtual Memory?**

Virtual memory is a memory-management technique that gives each process its own virtual address space.

An application uses virtual addresses rather than directly working with physical RAM addresses.

The operating system and hardware memory-management unit (MMU) translate virtual addresses into physical addresses.

Why is this useful?

- Process isolation.
- Better memory management.
- Applications get their own address spaces.
- Programs can use an address space larger than the available physical RAM, subject to system limits and backing storage.

**Memory address translation**

**Process A**

Virtual address space

MMU and page tables

**Physical RAM**

Physical memory frames

Each process has its own virtual address space. Different processes can use the same virtual address values while mapping them to different physical memory locations.

### **What is Paging?**

Paging is a memory-management technique that divides virtual memory into fixed-size blocks called pages.

Physical memory is divided into blocks called frames.

For example, suppose the page size is 4 KB.

- Virtual memory is divided into 4 KB pages.
- Physical memory is divided into 4 KB frames.
- Pages are mapped to available frames.


A page table stores the mapping between virtual pages and physical frames.

Example:

| Virtual page | Physical frame |
| ------------ | -------------- |
| Page 0       | Frame 4        |
| Page 1       | Frame 2        |
| Page 2       | Frame 7        |
| Page 3       | Frame 1        |

Notice that the pages don't need to occupy consecutive physical frames.

This allows flexible memory allocation.

### **What is a Page Fault?**

A page fault occurs when a process accesses a virtual memory page that is not currently mapped as a valid resident page in physical memory.

The CPU triggers an exception, and the operating system handles it.

There are different cases:

- The page is valid but not currently in RAM. The OS brings it into memory.
- The access violates memory permissions or refers to an invalid address. The OS may terminate the process or deliver an appropriate exception.

Example:

Suppose your application needs a page that has been moved to disk-backed storage.

The OS must retrieve it before the application continues using it.

This takes longer than accessing a page already in RAM.

Important: Not every page fault means an application has an error. Some page faults are normal parts of virtual memory management.

### **What is Thrashing?**

Thrashing occurs when a system spends excessive time moving pages between RAM and secondary storage instead of performing useful work.

Why does it happen?

- Too many active processes.
- Insufficient physical memory.
- High memory demand.
- Excessive page replacement.

The system becomes slow because memory-management overhead becomes excessive.

### **What is Segmentation?**

Segmentation divides a program's logical address space into variable-sized sections.

For example:

- Code segment
- Data segment
- Stack segment
- Heap segment

Unlike paging, segmentation uses variable-sized blocks.


### **Paging vs Segmentation**

| Paging                           | Segmentation                       |
| -------------------------------- | ---------------------------------- |
| Fixed-size blocks                | Variable-size blocks               |
| Uses pages and frames            | Uses logical segments              |
| Can cause internal fragmentation | Can cause external fragmentation   |
| Based on fixed-size memory units | Based on logical program divisions |

Internal fragmentation means allocated memory contains unused space inside an allocated block.

External fragmentation means free memory exists, but it is scattered across non-contiguous blocks.

Modern general-purpose systems commonly rely heavily on paging.

### **What is Stack Memory?**

The stack stores function execution information.

This includes:

- Function call information.
- Local variables in many execution models.
- Return addresses.
- Execution state.

Consider:

```
function calculateTotal() {
  const price = 100;
  const quantity = 3;

  return price * quantity;
}

calculateTotal();
```

When `calculateTotal()` executes, the JavaScript engine manages its execution context and associated data.

The conceptual call stack tracks function calls.

When the function returns, its execution frame is removed from the call stack.

### **What is Heap Memory?**

The heap is a memory area used for dynamically allocated objects and data.

Example:

```
const employee = {
  id: 101,
  name: "Ravi",
  salary: 50000
};
```

The object is managed as a heap object by the JavaScript engine.

The variable `employee` holds a reference to the object.

When the object is no longer reachable, the JavaScript garbage collector becomes eligible to reclaim its memory.

Important: The exact placement of JavaScript values depends on the engine. Stack and heap are useful conceptual models, not a promise about every implementation detail.

### **Stack vs Heap**

| Stack                                  | Heap                                                        |
| -------------------------------------- | ----------------------------------------------------------- |
| Tracks function execution              | Manages dynamically allocated objects                       |
| Function frames are added and removed  | Objects live according to their allocation and reachability |
| Usually has a more structured lifetime | Managed by the runtime and garbage collector in JavaScript  |
| Limited capacity                       | Typically much larger                                       |

### **What is Garbage Collection?**

Garbage collection is automatic memory management performed by the JavaScript engine.

It identifies objects that are no longer reachable and reclaims their memory.

Example:

```
let employee = {
  name: "Ravi"
};

employee = null;
```

Initially, `employee` references an object.

After assigning `null`, the variable no longer references that object.

If no other references exist, the object becomes eligible for garbage collection.

Important: Eligible for garbage collection does not mean the memory is reclaimed immediately.

### **What is a Memory Leak?**

A memory leak occurs when an application retains references to objects it no longer needs.

As a result, the garbage collector cannot reclaim those objects.

Example:

```
const employees = [];

function addEmployee() {
  employees.push({
    name: "Ravi",
    data: new Array(1000000).fill("test")
  });
}
```

Every call adds another object to the global array.

If the application never removes those objects, memory usage keeps growing.

In Vue applications, common sources of leaks include:

- Event listeners that are never removed.
- Timers that continue running after a component is destroyed.
- Subscriptions that are never stopped.
- Unnecessary references to large objects.

Example of cleaning up a timer in Vue:

```
import { onMounted, onUnmounted } from "vue";

let timer: ReturnType<typeof setInterval>;

onMounted(() => {
  timer = setInterval(() => {
    console.log("Running");
  }, 1000);
});

onUnmounted(() => {
  clearInterval(timer);
});
```

This prevents the timer from continuing after the component is unmounted.

### **Interview questions with answers**

**What is virtual memory?**

A memory-management technique that gives processes virtual address spaces and maps virtual addresses to physical memory.

**What is paging?**

A technique that divides virtual memory into fixed-size pages and physical memory into fixed-size frames.

**What is a page fault?**

An exception triggered when a memory access requires operating-system handling because the page is not currently available through a valid resident mapping.

**What is thrashing?**

Excessive paging that causes the system to spend too much time moving pages instead of executing useful work.

**What is the difference between paging and segmentation?**

Paging uses fixed-size blocks. Segmentation uses variable-sized logical memory sections.

**What is internal fragmentation?**

Unused space inside an allocated memory block.

**What is external fragmentation?**

Free memory scattered across non-contiguous blocks.

**What is garbage collection?**

Automatic reclamation of memory occupied by objects that are no longer reachable.

**What causes a JavaScript memory leak?**

Unnecessary retained references, such as uncleared timers, event listeners, or objects stored in long-lived collections.

**Does assigning&#x20;**`null`**&#x20;immediately free memory?**

No. It removes that reference. Garbage collection happens when the engine decides to reclaim eligible objects.

### **Key concepts to retain**

| Concept            | Meaning                                |
| ------------------ | -------------------------------------- |
| RAM                | Temporary working memory               |
| Virtual memory     | Per-process virtual address space      |
| Paging             | Fixed-size memory blocks               |
| Page fault         | Memory access requiring OS handling    |
| Thrashing          | Excessive paging overhead              |
| Segmentation       | Variable-sized logical memory sections |
| Stack              | Function execution information         |
| Heap               | Dynamically allocated objects          |
| Garbage collection | Reclaims unreachable objects           |
| Memory leak        | Unneeded objects remain reachable      |

## **Operating Systems: Memory Allocation and Page Replacement**

This lesson builds on virtual memory and paging. We'll focus on how the operating system allocates memory and decides which pages to remove when RAM becomes full.

### **Memory Allocation**

Memory allocation means assigning memory to a process or its data.

There are two broad approaches.

**Contiguous memory allocation**

A process receives one continuous block of physical memory.

Example:

Suppose RAM has 1,000 KB available.

A process requests 200 KB. The OS allocates a continuous 200 KB region.

**Example memory layout**

Process A

200 KB

Free memory

300 KB

Process B

200 KB

Free memory

300 KB

**Non-contiguous memory allocation**

A process's memory is stored across different physical memory locations.

Paging supports this approach.

For example, a process might have:

- Page 0 in Frame 4.
- Page 1 in Frame 8.
- Page 2 in Frame 2.

The pages belong to one virtual address space even though their physical frames are scattered.

### **Memory Allocation Strategies**

Operating systems have used several strategies to select a free memory block.

| Strategy  | How it works                                              |
| --------- | --------------------------------------------------------- |
| First Fit | Selects the first block large enough                      |
| Best Fit  | Selects the smallest block large enough                   |
| Worst Fit | Selects the largest available block                       |
| Next Fit  | Continues searching from the previous allocation position |

Example:

Free memory blocks:

`100 KB, 500 KB, 200 KB, 300 KB`

A process requests 180 KB.

- First Fit selects 500 KB.
- Best Fit selects 200 KB.
- Worst Fit selects 500 KB.
- Next Fit depends on where the previous search ended.

These strategies are especially relevant to contiguous memory allocation.

### **Fragmentation**

Fragmentation means memory is wasted because of how memory gets allocated and freed.

**Internal fragmentation**

Suppose a system allocates memory in blocks of 100 KB.

A process requests 75 KB.

The remaining 25 KB inside the allocated block is wasted.

**Internal fragmentation**

75 KB used

25

100 KB allocated, 75 KB used, 25 KB wasted

**External fragmentation**

Suppose free memory exists in separate blocks:

`50 KB + 100 KB + 150 KB`

Total free memory is 300 KB.

But a process requests one continuous block of 200 KB.

The allocation fails because no single free block is large enough.

**External fragmentation**

50 KB

100 KB

150 KB

300 KB free in total, but no continuous 200 KB block

### **What is Compaction?**

Compaction moves allocated memory blocks together to combine scattered free spaces into one larger block.

It helps reduce external fragmentation in systems using contiguous allocation.

However, moving memory takes time and requires updating relevant address mappings.

Paging largely avoids external fragmentation in physical frame allocation because pages can occupy separate frames.

### **What is Swapping?**

Swapping moves memory contents between RAM and secondary storage.

When RAM becomes constrained, the OS might move less-used memory pages or process memory to storage.

Later, the OS brings the required data back into RAM.

This frees physical memory for other work.

Swapping and paging are related, but they are not identical. Modern systems often move individual pages rather than swapping entire processes.

### **What is Page Replacement?**

Suppose RAM has space for only three pages.

All three frames are occupied.

A process requests another page.

The OS needs to decide which existing page to remove.

This decision is called page replacement.

Let's study the main algorithms.

### **FIFO: First In, First Out**

FIFO removes the page that entered memory first.

Example:

RAM holds three pages.

The incoming page sequence is:

`1, 2, 3, 4`

| Step | Incoming page | RAM contents | Result                |
| ---- | ------------- | ------------ | --------------------- |
| 1    | 1             | 1            | Page fault            |
| 2    | 2             | 1, 2         | Page fault            |
| 3    | 3             | 1, 2, 3      | Page fault            |
| 4    | 4             | 2, 3, 4      | Page fault, removes 1 |

FIFO is simple, but it doesn't consider how frequently or recently a page is used.

### **LRU: Least Recently Used**

LRU removes the page that has not been used for the longest time.

Consider this page sequence:

`1, 2, 3, 1, 4`

RAM has three frames.

| Step | Incoming page | RAM contents | Result                |
| ---- | ------------- | ------------ | --------------------- |
| 1    | 1             | 1            | Page fault            |
| 2    | 2             | 1, 2         | Page fault            |
| 3    | 3             | 1, 2, 3      | Page fault            |
| 4    | 1             | 1, 2, 3      | Hit                   |
| 5    | 4             | 1, 3, 4      | Page fault, removes 2 |

Why remove page 2?

- Page 1 was recently used.
- Page 3 was used more recently than page 2.
- Page 2 was the least recently used page.

LRU uses past access history to make its decision.

### **Optimal Page Replacement**

Optimal replacement removes the page whose next use is farthest in the future.

Example:

RAM has three frames.

Page sequence:

`1, 2, 3, 4, 1, 2`

When page 4 arrives, RAM contains:

`1, 2, 3`

Looking at the remaining sequence:

`1, 2`

Page 3 is never used again.

So the optimal algorithm removes page 3.

This algorithm produces the minimum possible number of page faults for a known reference sequence.

However, a real operating system cannot know the future page references in advance. Optimal replacement is mainly used as a theoretical benchmark.

### **Comparing Page Replacement Algorithms**

| Algorithm | Replacement rule                   |
| --------- | ---------------------------------- |
| FIFO      | Oldest loaded page                 |
| LRU       | Least recently used page           |
| Optimal   | Page needed farthest in the future |

Remember:

- FIFO considers arrival order.
- LRU considers past usage.
- Optimal considers future usage.

### **What is Belady's Anomaly?**

Belady's Anomaly is a situation where increasing the number of page frames increases the number of page faults.

It can occur with FIFO page replacement.

This is surprising because adding more RAM frames might seem like it should always reduce page faults.

LRU and Optimal do not suffer from Belady's Anomaly.

### **Interview questions with answers**

**What is the difference between internal and external fragmentation?**

Internal fragmentation wastes space inside an allocated block. External fragmentation occurs when free memory is scattered across separate blocks.

**What is compaction?**

Compaction moves allocated blocks together to combine scattered free memory.

**What is swapping?**

Swapping moves memory contents between RAM and secondary storage to manage memory pressure.

**What is page replacement?**

The OS selects an existing page to remove when a new page needs a physical frame and no suitable free frame is available.

**How does FIFO work?**

It removes the page that entered memory first.

**How does LRU work?**

It removes the page that has not been accessed for the longest time.

**Why is Optimal page replacement not practical?**

It requires knowledge of future memory accesses, which a real OS cannot know in advance.

**What is Belady's Anomaly?**

Increasing the number of page frames sometimes increases page faults under FIFO.

**Which algorithms avoid Belady's Anomaly?**

LRU and Optimal are stack algorithms and do not exhibit this anomaly.

### **Quick revision**

| Term             | Meaning                                     |
| ---------------- | ------------------------------------------- |
| First Fit        | First suitable free block                   |
| Best Fit         | Smallest suitable free block                |
| Worst Fit        | Largest free block                          |
| Compaction       | Combines scattered free spaces              |
| Swapping         | Moves memory contents to or from storage    |
| FIFO             | Removes oldest loaded page                  |
| LRU              | Removes least recently used page            |
| Optimal          | Removes page needed farthest in future      |
| Belady's Anomaly | More frames can cause more FIFO page faults |

## **Operating Systems: File Systems, I/O Management and Interrupts**

These concepts explain how an operating system stores files, communicates with hardware, and responds to events.

### **What is a File System?**

A file system is the method an operating system uses to organize, store, retrieve, and manage files on a storage device.

For example, when you save a JavaScript file in VS Code, the operating system uses a file system to store it on your SSD.

Common file systems include:

| File system | Common usage                    |
| ----------- | ------------------------------- |
| NTFS        | Windows                         |
| FAT32       | USB drives and older devices    |
| exFAT       | USB drives and external storage |
| ext4        | Linux                           |
| APFS        | macOS                           |

### **How does a file system organize data?**

A file system manages:

- Files and directories.
- File names and metadata.
- Storage locations.
- Permissions.
- Free and occupied storage space.

Consider this folder structure:

```
EmployeeManagement/
│
├── src/
│   ├── components/
│   │   └── EmployeeList.vue
│   │
│   ├── services/
│   │   └── employeeService.js
│   │
│   └── App.vue
│
├── package.json
└── README.md
```

The file system maintains the information needed to locate and access these files.

### **What is a File Descriptor?**

A file descriptor is an identifier that a process uses to access an opened file or another I/O resource.

For example, a program opens a file.

The operating system returns a file descriptor. The program uses it to perform operations such as reading and writing.

In Unix-like systems, common standard file descriptors are:

| Descriptor | Purpose         |
| ---------- | --------------- |
| 0          | Standard input  |
| 1          | Standard output |
| 2          | Standard error  |

These are commonly called stdin, stdout, and stderr.

### **What is I/O Management?**

I/O stands for Input/Output.

Input means receiving data. Output means sending data.

Examples:

- Keyboard input.
- Mouse input.
- Reading files.
- Writing files.
- Network communication.
- Displaying information on a screen.

The operating system coordinates communication between applications and hardware devices.

### **What is a Device Driver?**

A device driver is software that allows the operating system to communicate with a hardware device.

Examples:

- Printer driver.
- Graphics driver.
- Network adapter driver.
- Audio driver.

Consider printing a document:

- You click Print in an application.
- The application requests printing through the OS.
- The OS communicates with the printer through the appropriate driver.
- The printer receives the data and prints the document.

The application does not need to know every hardware-specific detail.

### **What is Buffering?**

Buffering temporarily stores data while it moves between two components.

Why is it needed?

Different devices operate at different speeds.

Example:

Suppose an application produces data faster than a printer can print it.

A buffer temporarily holds the data until the printer processes it.

### **What is Caching?**

Caching stores frequently accessed data so future requests are faster.

Example:

When you access a frequently used file, the operating system might keep its contents in memory.

A later access might be served from memory rather than reading the SSD again.

### **Buffering vs Caching**

| Buffering                                   | Caching                                |
| ------------------------------------------- | -------------------------------------- |
| Handles differences in data transfer speeds | Speeds up repeated access              |
| Temporarily holds data in transit           | Retains useful copies of data          |
| Example: print queue                        | Example: frequently accessed file data |

### **What is Spooling?**

Spooling stores jobs in a queue until a device is ready to process them.

Example:

You send five documents to a printer.

The operating system places the print jobs in a queue.

The printer processes them one by one.

This lets applications submit jobs without waiting for the printer to finish each document.

### **What is an Interrupt?**

An interrupt is a signal or event that causes the CPU to pause its current execution flow and handle something requiring attention.

Example:

You press a key on your keyboard.

- The keyboard generates an event.
- The hardware signals the CPU.
- The CPU handles the interrupt.
- The operating system processes the keyboard input.


Interrupts allow the CPU to respond to events without constantly checking every device.

### **What is Polling?**

Polling means repeatedly checking whether a device or event needs attention.

For example, a CPU might repeatedly check whether a device has completed an operation.

| Interrupt                               | Polling               |
| --------------------------------------- | --------------------- |
| Device signals when attention is needed | CPU checks repeatedly |
| Avoids constant checking                | Can waste CPU time    |
| Event-driven notification               | Repeated checking     |

Polling is still useful in some systems and hardware designs. It is not always inefficient.

### **What is DMA?**

DMA stands for Direct Memory Access.

It allows certain hardware devices to transfer data directly to or from RAM with limited CPU involvement.

Example:

A storage device needs to transfer a large block of data into RAM.

Instead of making the CPU handle every byte, a DMA controller manages the transfer.

The CPU can perform other work during much of the transfer.

After the transfer, the device often notifies the CPU through an interrupt.

### **Disk Scheduling**

When a traditional hard disk receives multiple read and write requests, the OS needs to decide the order in which to process them.

Disk scheduling algorithms help reduce mechanical movement of the disk head.

These algorithms are especially relevant to HDDs. SSDs have no mechanical disk head, so their performance characteristics differ.

**FCFS: First Come, First Served**

Processes disk requests in arrival order.

Simple and fair, but it might cause unnecessary head movement.

**SSTF: Shortest Seek Time First**

Processes the request closest to the current disk head position.

It often reduces movement but can cause starvation for distant requests.

**SCAN**

The disk head moves in one direction, servicing requests along the way. At the end of the direction, it reverses.

It is also called the elevator algorithm.

**C-SCAN**

The disk head services requests in one direction. After reaching the end, it returns to the beginning and continues in the same direction.

### **Disk Scheduling Comparison**

| Algorithm | Main idea                               |
| --------- | --------------------------------------- |
| FCFS      | Arrival order                           |
| SSTF      | Closest request                         |
| SCAN      | Moves back and forth                    |
| C-SCAN    | Services in one direction, then returns |

### **What is System Performance?**

Operating system performance depends on several factors.

- CPU utilization: How much time the CPU spends working.
- Throughput: How many jobs finish in a given time.
- Turnaround time: Total time from submission to completion.
- Waiting time: Time spent waiting in the ready queue.
- Response time: Time until the system first responds.

These measurements help evaluate scheduling and overall system behavior.

### **Interview questions with answers**

**What is a file system?**

A structure used by an operating system to organize, store, retrieve, and manage files.

**What is a device driver?**

Software that allows the operating system to communicate with hardware devices.

**What is buffering?**

Temporarily holding data while it moves between components with different processing speeds.

**What is caching?**

Keeping frequently accessed data for faster future access.

**What is spooling?**

Placing jobs in a queue until a device is ready to process them.

**What is an interrupt?**

A signal or event that causes the CPU to handle something requiring attention.

**What is the difference between polling and interrupts?**

Polling repeatedly checks for events. Interrupts notify the CPU when attention is required.

**What is DMA?**

Direct Memory Access allows hardware devices to transfer data to or from RAM with limited CPU involvement.

**What is the difference between SCAN and C-SCAN?**

SCAN services requests while moving in both directions. C-SCAN services requests in one direction and returns to the beginning before continuing.

**Why is SSTF potentially unfair?**

Requests far from the current disk-head position might wait for a long time.

### **Operating Systems revision**

You have now covered these core areas:

| Area                   | Concepts                                     |
| ---------------------- | -------------------------------------------- |
| OS fundamentals        | Kernel, system calls, user mode, kernel mode |
| Processes and threads  | Context switching, concurrency, parallelism  |
| CPU scheduling         | FCFS, SJF, Round Robin, Priority             |
| Synchronization        | Mutex, semaphore, race conditions, deadlocks |
| Memory management      | Virtual memory, paging, segmentation         |
| Memory allocation      | Fragmentation, swapping, page replacement    |
| File systems           | Files, directories, file descriptors         |
| I/O management         | Drivers, buffering, caching, spooling        |
| Hardware communication | Interrupts, polling, DMA                     |
| Disk scheduling        | FCFS, SSTF, SCAN, C-SCAN                     |

## **Operating Systems: Interview Assessment**

### **Conceptual interview questions**

**What happens when you open an application?**

Answer:

- The OS locates the application executable.
- It creates a process.
- It establishes the process's virtual address space.
- It loads the required code and data into memory as needed.
- It creates the initial thread.
- The CPU scheduler gives the thread execution time.

The application begins executing.

**Can two processes have the same virtual memory address?**

Answer: Yes.

Each process has its own virtual address space. The same virtual address in two processes can map to different physical memory locations.

**What happens during a context switch?**

Answer:

The OS saves the execution state of the current process or thread and restores the state of another.

The saved state includes information such as CPU registers and the program counter.

Context switching allows the CPU to share execution time among multiple tasks.

**What is the difference between a process and a thread?**

Answer:

- A process has its own virtual address space and operating-system resources.
- Threads within a process share its address space and many resources.
- Each thread has its own execution state and stack.

**Why do race conditions occur?**

Answer:

They occur when multiple threads access shared data concurrently and the final result depends on the order of execution.

**What is the difference between deadlock and starvation?**

Answer:

- Deadlock: Processes are permanently blocked while waiting for resources held by one another.
- Starvation: A process waits indefinitely because other processes keep getting the required resources.

**Can a page fault occur without an application error?**

Answer: Yes.

A valid page might not currently be resident in RAM. The OS handles the page fault and retrieves the page.

**What is the difference between a page fault and a segmentation fault?**

Answer:

- A page fault is an event that triggers OS memory-management handling.
- A segmentation fault is an error caused by an invalid memory access on systems that report this type of exception.

A page fault does not automatically mean a segmentation fault.

### **Scenario-based interview questions**

**Scenario: Your application becomes slow when you open many browser tabs. Why?**

Answer:

Possible reasons include:

- High RAM usage.
- Increased CPU usage.
- Memory pressure.
- Excessive paging.
- Heavy JavaScript execution.
- Resource-intensive browser extensions.

If the OS repeatedly moves pages between RAM and storage, the system might experience thrashing.

**Scenario: Two threads increment a shared counter 1,000 times each. The expected result is 2,000, but the actual result is 1,500. Why?**

Answer:

This is a race condition.

An increment typically involves multiple steps:

```
Read counter
Add 1
Write counter
```

Two threads might read the same old value before either writes its update.

One update gets lost.

A mutex or another suitable synchronization mechanism protects the shared operation.

**Scenario: A process is using 100% CPU. Does this mean the entire computer is using 100% CPU?**

Answer: No.

A single process or thread might use one CPU core fully while other cores remain available.

Total CPU utilization depends on the number of cores and how the operating system reports usage.

**Scenario: A process requests 200 KB, but the largest continuous free memory block is only 150 KB. Total free memory is 500 KB. Why might allocation fail?**

Answer:

External fragmentation.

There is enough total free memory, but no single continuous block is large enough for the request.

**Scenario: A system has plenty of free disk space but cannot allocate more RAM to an application. Why?**

Answer:

Disk capacity and RAM capacity are different resources.

Free SSD space does not mean the system has enough physical memory or available virtual address space for the requested allocation.

### **Numerical problem: CPU Scheduling**

Let's calculate waiting time and turnaround time using First Come, First Served (FCFS).

Consider these processes:

| Process | Arrival time | Burst time |
| ------- | ------------ | ---------- |
| P1      | 0            | 5          |
| P2      | 1            | 3          |
| P3      | 2            | 2          |

Burst time means the CPU time required by a process.

FCFS runs processes in arrival order.

**Gantt chart**

**P1**

**P2**

**P3**

05810

**Waiting time**

Waiting time = Start time − Arrival time

| Process | Start time | Arrival time | Waiting time |
| ------- | ---------- | ------------ | ------------ |
| P1      | 0          | 0            | 0            |
| P2      | 5          | 1            | 4            |
| P3      | 8          | 2            | 6            |

Average waiting time:

(0+4+6)/3 = 3.33

**Turnaround time**

Turnaround time = Completion time − Arrival time

| Process | Completion time | Arrival time | Turnaround time |
| ------- | --------------- | ------------ | --------------- |
| P1      | 5               | 0            | 5               |
| P2      | 8               | 1            | 7               |
| P3      | 10              | 2            | 8               |

Average turnaround time:

(5+7+8)/3 = 6.67

Remember:

- Waiting time measures time spent waiting for CPU execution.
- Turnaround time measures total time from arrival to completion.

### **Numerical problem: LRU Page Replacement**

Suppose RAM has three page frames.

Reference string:

`1, 2, 3, 1, 4, 2, 5`

Find the number of page faults using LRU.

We'll solve it step by step.

| Incoming page | Frame 1 | Frame 2 | Frame 3 | Result           |
| ------------- | ------- | ------- | ------- | ---------------- |
| 1             | 1       | -       | -       | Fault            |
| 2             | 1       | 2       | -       | Fault            |
| 3             | 1       | 2       | 3       | Fault            |
| 1             | 1       | 2       | 3       | Hit              |
| 4             | 1       | 4       | 3       | Fault, removes 2 |
| 2             | 1       | 4       | 2       | Fault, removes 3 |
| 5             | 5       | 4       | 2       | Fault, removes 1 |

Total page faults = 6.

Total page hits = 1.

Why does LRU remove page 2 when page 4 arrives?

- Page 1 was recently accessed.
- Page 2 was last accessed before page 3.
- Page 3 was accessed more recently than page 2.

Therefore, page 2 is the least recently used.

### **Numerical problem: Deadlock**

Suppose:

- Process P1 holds Resource A and waits for Resource B.
- Process P2 holds Resource B and waits for Resource A.

What happens?

**P1 holds A**

Waiting for B

**P2 holds B**

Waiting for A

Deadlock

Both processes wait indefinitely.

This is a deadlock because the circular wait condition exists along with the other necessary deadlock conditions.

A common prevention technique is to enforce a consistent resource acquisition order.

### **Important interview connections**

Operating Systems concepts also help you understand application development:

| OS concept         | Software engineering connection   |
| ------------------ | --------------------------------- |
| Processes          | Browser and application execution |
| Threads            | Background work and concurrency   |
| Synchronization    | Shared data protection            |
| Virtual memory     | Process isolation                 |
| Paging             | Memory pressure                   |
| Garbage collection | JavaScript memory management      |
| File systems       | File handling                     |
| Interrupts         | Hardware and event handling       |
| CPU scheduling     | Performance and responsiveness    |

## **Operating Systems: Process Creation, Termination and IPC**

We've already covered what a process is, how threads work, and how the CPU schedules them.

Now let's understand how processes are created, how they finish, and how they communicate with one another.

### **Process Creation**

A process is a running instance of a program.

When you open an application, the operating system creates a process to execute it.

For example, when you open VS Code:

- The OS receives a request to start the application.
- It creates a process.
- It assigns a Process ID (PID).
- It establishes the process's virtual address space.
- It initializes the required resources.
- It creates the initial thread.
- The scheduler eventually gives the thread CPU time.

### **Parent and Child Processes**

A process can create another process.

- The process that creates another process is the parent.
- The newly created process is the child.

Example:

Suppose you open a terminal and execute:

```
node app.js
```

The terminal process starts the Node.js process to execute your application.

Conceptually:

**Parent process**

Terminal

**Child process**

Node.js application

A child process typically inherits or receives some resources and environment information from its parent, depending on the operating system and creation method.

### **How Does an OS Create Processes?**

In Unix-like operating systems, two important system calls are:

- `fork()`: Creates a child process.
- `exec()`: Replaces the current process's program with another program.

Example in C:

```
#include <stdio.h>
#include <unistd.h>

int main() {
    fork();

    printf("Hello\n");

    return 0;
}
```

What happens?

- Initially, one process executes the program.
- `fork()` creates a child process.
- Both parent and child continue execution after `fork()`.
- Both execute the `printf()` statement.

Expected output:

```
Hello
Hello
```

The order is not guaranteed.

Why?

The CPU scheduler decides which process executes first.

Important: `fork()` is a Unix-like operating-system concept. Windows uses different process-creation APIs.

### **What is Process Termination?**

Process termination means a process stops executing.

Common reasons include:

- The program finishes successfully.
- The program encounters an error.
- The user closes the application.
- The operating system terminates the process.
- Another process requests termination, subject to permissions and OS rules.

Example:

```
console.log("Application started");

console.log("Processing data");

console.log("Application finished");
```

After the program finishes and no further work remains, its process eventually terminates.

The OS then reclaims its process resources.

### **What is an Exit Status?**

An exit status tells the parent process how a child process finished.

Common convention:

| Exit status | Meaning                            |
| ----------- | ---------------------------------- |
| 0           | Success                            |
| Non-zero    | Error or another failure condition |

Example:

```
node app.js
echo $?
```

On Unix-like shells, `$?` displays the exit status of the previous command.

A successful program commonly returns `0`.

### **What is a Zombie Process?**

A zombie process is a child process that has finished execution, but its parent has not yet collected its termination status.

The OS retains a small process-table entry so the parent can retrieve the child's exit information.

Example:

- Parent creates a child.
- Child finishes execution.
- Parent does not collect the child's exit status.
- Child remains as a zombie until its status is collected or the parent exits.

A zombie is not actively executing. It does not continue consuming CPU time.

### **What is an Orphan Process?**

An orphan process is a child process whose parent terminates before it.

On Unix-like systems, the orphan is typically adopted by a system process or a designated subreaper.

**Zombie vs Orphan**

**Zombie**

Child has finished, but the parent has not collected its exit status.

**Orphan**

Parent has terminated while the child is still running.

### **Inter-Process Communication (IPC)**

IPC stands for Inter-Process Communication.

It refers to mechanisms that allow separate processes to exchange data and coordinate their activities.

Why is IPC needed?

Consider a browser:

- One process handles browser interface work.
- Another process handles a web page.
- Another process might handle GPU operations.

These processes often need to communicate.

They cannot simply access each other's private memory as if they shared one address space.

IPC provides controlled ways to exchange information.

### **Common IPC Mechanisms**

**Pipes**

A pipe allows data to flow between processes.

Example:

```
ls | grep ".js"
```

What happens?

- `ls` produces a list of files.
- The pipe transfers its output.
- `grep` reads that output.
- `grep` displays matching JavaScript filenames.

**Message Queues**

Processes send and receive messages through a queue managed by the operating system or another messaging service.

Example:

- Process A sends a message: `Order created`.
- Process B receives the message.
- Process B starts processing the order.

**Shared Memory**

Two or more processes access a shared memory region.

This allows fast data exchange because they access the same memory region rather than repeatedly copying data through a message interface.

However, shared memory requires synchronization to prevent race conditions.

**Sockets**

Sockets allow processes to communicate through a communication endpoint.

They support communication:

- Between processes on the same computer.
- Between processes on different computers over a network.

Example:

Your frontend application sends an HTTP request to a backend server.

The browser and server communicate through network connections using sockets beneath higher-level protocols.

**Signals**

Signals notify a process that an event has occurred.

Example on Unix-like systems:

```
kill -TERM 1234
```

This requests termination of the process with PID 1234.

A signal is a notification mechanism, not a general-purpose data-transfer mechanism.

### **IPC Comparison**

| Mechanism      | Main purpose                              |
| -------------- | ----------------------------------------- |
| Pipes          | Stream data between processes             |
| Message queues | Exchange structured messages              |
| Shared memory  | Share data through a common memory region |
| Sockets        | Communicate locally or across networks    |
| Signals        | Notify processes of events                |

### **Shared Memory vs Message Passing**

| Shared memory                           | Message passing                                  |
| --------------------------------------- | ------------------------------------------------ |
| Processes access a common memory region | Processes exchange messages                      |
| Often efficient for large data exchange | Often simpler to isolate and coordinate          |
| Requires careful synchronization        | Communication mechanism handles message transfer |
| Example: shared data buffer             | Example: message queue                           |

### **Interview questions with answers**

**What happens when a process is created?**

The OS creates a process entry, assigns an identifier, establishes its address space and resources, and prepares its initial thread for execution.

**What is the difference between&#x20;**`fork()`**&#x20;and&#x20;**`exec()`**?**

`fork()` creates a child process. `exec()` replaces the current process's program with another program.

**What is a zombie process?**

A terminated child process whose parent has not yet collected its exit status.

**What is an orphan process?**

A child process whose parent terminates before the child.

**What is IPC?**

Mechanisms that allow separate processes to exchange information and coordinate execution.

**Why is shared memory fast?**

Processes access a common memory region, avoiding some of the overhead associated with repeatedly transferring data through messages.

**Why does shared memory require synchronization?**

Multiple processes might access or modify the same data concurrently. Synchronization prevents race conditions and inconsistent results.

**What is the difference between a pipe and a socket?**

A pipe is commonly used for communication between related processes on the same machine. A socket supports local or network communication and offers more flexible communication patterns.

**Can a parent process terminate while its child continues running?**

Yes. The child becomes an orphan and is typically adopted by a system process or subreaper on Unix-like systems.

### **Practical connection to your development work**

When you run:

```
npm run dev
```

Several things happen:

- Your terminal starts the npm process.
- npm executes the configured development script.
- The Vite development server starts.
- The server listens for incoming connections.
- Your browser connects to the development server.

This gives you a practical example of processes, process creation, sockets, and inter-process communication.

## **Operating Systems: Thread Models and Multithreading**

We've already learned that a process can contain multiple threads.

Now let's understand how operating systems manage threads and how multiple threads execute within a process.

### **What is Multithreading?**

Multithreading means running multiple threads within a single process.

Each thread performs a separate sequence of instructions.

Threads within the same process share:

- Code.
- Data.
- Heap memory.
- Process resources.

Each thread maintains its own:

- Stack.
- CPU registers.
- Program counter.
- Execution state.

Example:

Consider a browser application.

Different threads might handle:

- User interface work.
- Background calculations.
- Network operations.
- Rendering tasks.

This helps the application perform multiple activities without making every operation wait for one thread.

### **Single-threaded vs Multithreaded**

**Single-threaded process**

A process has one thread executing its instructions.

```
Process
   |
   └── Thread 1
```

If that thread performs a long-running operation, other work on that thread must wait.

**Multithreaded process**

A process has multiple threads.

```
Process
   |
   ├── Thread 1
   ├── Thread 2
   └── Thread 3
```

Threads share process resources but execute independently.

### **What are User-Level Threads?**

User-level threads are managed by a thread library in user space rather than directly by the operating system kernel.

The application or runtime manages operations such as:

- Creating threads.
- Scheduling threads.
- Switching between threads.

The kernel might see the process as having only one schedulable execution entity, depending on the thread model.

Advantages:

- Thread operations can be fast.
- Scheduling can be customized by the runtime.
- The application has more control over thread management.

Disadvantages:

In a many-to-one implementation, if one thread makes a blocking system call, the entire process might block.

Also, multiple user-level threads cannot execute in parallel on multiple CPU cores when they all map to one kernel thread.

### **What are Kernel-Level Threads?**

Kernel-level threads are managed by the operating system kernel.

The OS knows about individual threads and schedules them for CPU execution.

Advantages:

- Threads can run on different CPU cores in parallel.
- One blocked thread does not necessarily block other threads.
- The OS manages thread scheduling.

Disadvantages:

- Thread operations involve kernel participation.
- Creating and switching threads can have greater overhead than purely user-space operations.

### **User-Level vs Kernel-Level Threads**

| User-level threads                      | Kernel-level threads                     |
| --------------------------------------- | ---------------------------------------- |
| Managed by user-space runtime/library   | Managed by OS kernel                     |
| Kernel might not see individual threads | Kernel sees individual threads           |
| Fast user-space management              | Requires kernel participation            |
| Parallelism depends on mapping model    | Supports parallel execution across cores |

### **Thread Mapping Models**

The mapping model describes how user-level threads connect to kernel-level threads.

**Many-to-One**

Many user threads map to one kernel thread.

**Many-to-One**

**U1**

**U2**

**U3**

**K1**

Characteristics:

- Multiple user threads share one kernel thread.
- Only one thread can execute at a time.
- A blocking system call can block the entire process.

**One-to-One**

Each user thread maps to one kernel thread.

**One-to-One**

**U1**

**K1**

**U2**

**K2**

**U3**

**K3**

Characteristics:

- Each user thread has a corresponding kernel thread.
- Multiple threads can execute in parallel.
- Creating many threads increases kernel resource usage.

**Many-to-Many**

Many user threads map to multiple kernel threads.

**Many-to-Many**

**U1**

**U2**

**U3**

**U4**

**K1**

**K2**

Characteristics:

- Multiple user threads are multiplexed over multiple kernel threads.
- Supports parallel execution.
- The runtime and OS coordinate thread management.

### **What is Thread Pooling?**

Creating a new thread for every small task can introduce overhead.

A thread pool maintains a group of reusable worker threads.

When a task arrives:

- The task enters a queue.
- An available worker takes the task.
- The worker executes it.
- The worker becomes available for another task.

Example:

A server receives 100 requests.

Instead of creating 100 threads immediately, it might use a pool of 10 worker threads to process tasks.

Thread pools help control resource usage and reduce repeated thread creation.

### **What is Multitasking vs Multithreading?**

These terms are related but different.

| Multitasking                                  | Multithreading                                      |
| --------------------------------------------- | --------------------------------------------------- |
| Multiple processes make progress              | Multiple threads make progress                      |
| Processes have separate address spaces        | Threads in one process share an address space       |
| Example: browser and VS Code running together | Example: multiple worker threads in one application |

### **How does JavaScript relate to threading?**

JavaScript commonly executes application code on a main thread in browser environments.

However, it supports additional execution contexts.

**Web Workers**

Web Workers execute JavaScript in background threads.

Example:

```
const worker = new Worker("worker.js");

worker.postMessage(1000000);

worker.onmessage = (event) => {
  console.log("Result:", event.data);
};
```

The main thread sends a message to the worker.

The worker performs its calculation and sends a result back.

The worker has a separate execution context. Communication normally happens through messages, although shared memory is also possible using `SharedArrayBuffer` with suitable synchronization.

**Node.js Worker Threads**

Node.js also provides worker threads for CPU-intensive JavaScript tasks.

Example:

```
const { Worker } = require("node:worker_threads");

const worker = new Worker("./worker.js");
```

These workers execute JavaScript in separate threads.

Remember: JavaScript's asynchronous operations do not automatically mean that JavaScript code runs on multiple threads. Promises and `async/await` manage asynchronous control flow, while workers provide separate JavaScript execution threads.

### **Interview questions with answers**

**What is multithreading?**

Executing multiple threads within one process.

**Do threads share memory?**

Threads in the same process share the process's address space and resources, but each thread has its own stack and execution state.

**What is a user-level thread?**

A thread managed by a user-space library or runtime.

**What is a kernel-level thread?**

A thread managed and scheduled by the operating system kernel.

**Which thread model allows multiple user threads to run on multiple CPU cores?**

One-to-one and many-to-many models support this, provided multiple kernel threads are available and the system has multiple cores.

**What is the main problem with the many-to-one model?**

A blocking operation by one thread can block the entire process, and the threads cannot execute in parallel across CPU cores.

**Why do applications use thread pools?**

To reuse worker threads, reduce creation overhead, and control resource usage.

**Are JavaScript Promises multithreaded?**

No. Promises represent asynchronous results. They do not automatically create new JavaScript execution threads.

**What is the difference between Web Workers and the main JavaScript thread?**

Web Workers execute JavaScript in separate background threads and communicate with the main thread through messaging or shared memory.

### **Important concepts to remember**

| Concept             | Meaning                                      |
| ------------------- | -------------------------------------------- |
| Multithreading      | Multiple threads in one process              |
| User-level thread   | Managed in user space                        |
| Kernel-level thread | Managed by OS kernel                         |
| Many-to-One         | Many user threads to one kernel thread       |
| One-to-One          | Each user thread maps to one kernel thread   |
| Many-to-Many        | Many user threads to multiple kernel threads |
| Thread pool         | Reusable worker threads                      |
| Web Worker          | Background JavaScript execution thread       |

## **Operating Systems: Deadlock Prevention, Avoidance and Detection**

We've already learned what deadlock means and its four necessary conditions.

Now we'll study how an operating system prevents deadlocks, avoids them, detects them, and recovers from them.

These are important Operating Systems interview topics.

### **What is Deadlock?**

A deadlock occurs when two or more processes wait indefinitely for resources held by one another.

Example:

- Process P1 holds Resource A and waits for Resource B.
- Process P2 holds Resource B and waits for Resource A.
- Neither process releases its resource.
- Both remain blocked.

**Deadlock example**

**P1 holds A**

Waiting for B

**P2 holds B**

Waiting for A

Both processes are blocked

### **Four Necessary Conditions for Deadlock**

All four conditions must exist simultaneously for a deadlock to occur.

| Condition        | Meaning                                                  |
| ---------------- | -------------------------------------------------------- |
| Mutual exclusion | A resource is used by only one process at a time         |
| Hold and wait    | A process holds one resource while waiting for another   |
| No preemption    | Resources cannot be forcibly taken away                  |
| Circular wait    | Processes form a circular chain of resource dependencies |

If the OS prevents at least one of these conditions, it prevents deadlock.

### **Deadlock Prevention**

Deadlock prevention means designing the system so at least one necessary deadlock condition cannot occur.

Let's understand each approach.

**Prevent mutual exclusion**

Make resources shareable where possible.

Example: Multiple processes can read the same read-only file without requiring exclusive access.

However, some resources, such as a printer during a particular print operation, require controlled exclusive access.

**Prevent hold and wait**

Require a process to request all required resources before execution.

If all resources are unavailable, the process waits without holding any of them.

Disadvantage: Resources might remain unused while reserved.

**Prevent no preemption**

Allow the OS to take resources away from a process under suitable conditions.

This works for some resources but not all. A partially completed operation might not be safe to interrupt.

**Prevent circular wait**

Establish a fixed order for acquiring resources.

Example:

Always acquire Resource A before Resource B.

If every process follows the same order, circular waiting between these resources cannot occur.

This is a common practical prevention technique.

### **Deadlock Avoidance**

Deadlock avoidance checks whether granting a resource request will leave the system in a safe state.

A safe state means there is at least one order in which all processes can finish using the currently available resources and their remaining maximum needs.

The OS grants a request only when the resulting state remains safe.

This is different from prevention:

- Prevention breaks a necessary deadlock condition.
- Avoidance checks resource requests before granting them.

### **What is the Banker's Algorithm?**

Banker's Algorithm is a deadlock avoidance algorithm.

It checks whether granting a resource request keeps the system in a safe state.

Let's solve a numerical example.

Suppose a system has three resource types:

- A = 10 instances.
- B = 5 instances.
- C = 7 instances.

There are five processes.

**Allocation matrix**

This shows the resources currently allocated to each process.

| Process | A | B | C |
| ------- | - | - | - |
| P0      | 0 | 1 | 0 |
| P1      | 2 | 0 | 0 |
| P2      | 3 | 0 | 2 |
| P3      | 2 | 1 | 1 |
| P4      | 0 | 0 | 2 |

**Maximum matrix**

This shows the maximum resources each process might request.

| Process | A | B | C |
| ------- | - | - | - |
| P0      | 7 | 5 | 3 |
| P1      | 3 | 2 | 2 |
| P2      | 9 | 0 | 2 |
| P3      | 2 | 2 | 2 |
| P4      | 4 | 3 | 3 |

**Available resources**

Total resources minus allocated resources:

Available = (3,3,2)

**Need matrix**

Need tells us how many additional resources each process requires to reach its maximum allocation.

Need = Maximum - Allocation

| Process | A | B | C |
| ------- | - | - | - |
| P0      | 7 | 4 | 3 |
| P1      | 1 | 2 | 2 |
| P2      | 6 | 0 | 0 |
| P3      | 0 | 1 | 1 |
| P4      | 4 | 3 | 1 |

Now let's find a safe sequence.

Initial available resources:

(3,3,2)

**Check P1**

P1 needs:

(1,2,2)

Available:

(3,3,2)

P1's need is less than or equal to the available resources.

So P1 can finish.

After P1 finishes, it releases its allocation:

(2,0,0)

New available:

(5,3,2)

**Check P3**

P3 needs:

(0,1,1)

It can finish and release:

(2,1,1)

New available:

(7,4,3)

**Check P4**

P4 needs:

(4,3,1)

It can finish and release:

(0,0,2)

New available:

(7,4,5)

**Check P0**

P0 needs:

(7,4,3)

It can finish and release:

(0,1,0)

New available:

(7,5,5)

**Check P2**

P2 needs:

(6,0,0)

It can finish.

Safe state

The safe sequence is:

P1 -> P3 -> P4 -> P0 -> P2

All five processes can finish.

This is the central idea behind Banker's Algorithm.

### **Deadlock Detection**

Deadlock detection means allowing deadlocks to occur and checking whether the system has entered a deadlocked state.

The OS examines resource allocation and waiting relationships.

For example:

- P1 waits for a resource held by P2.
- P2 waits for a resource held by P3.
- P3 waits for a resource held by P1.

The circular dependency indicates a deadlock when the relevant resource-allocation conditions are satisfied.

For a single instance of each resource type, a cycle in the resource-allocation graph indicates deadlock.

For multiple resource instances, detecting a cycle alone is not always sufficient. The OS needs a more detailed detection algorithm.

### **Deadlock Recovery**

After detecting a deadlock, the OS needs a recovery strategy.

Common approaches include:

**Terminate processes**

- Terminate all deadlocked processes.
- Or terminate them one at a time until the deadlock disappears.

**Resource preemption**

Take resources from selected processes and reassign them.

This requires care. The OS must consider whether the affected process can safely resume.

**Rollback**

Return a process to a previously saved safe state and restart it later.

This requires checkpoints or another recovery mechanism.

### **Prevention vs Avoidance vs Detection**

| Approach   | Main idea                                            |
| ---------- | ---------------------------------------------------- |
| Prevention | Break at least one necessary condition               |
| Avoidance  | Grant requests only when the resulting state is safe |
| Detection  | Find deadlocks after they occur                      |
| Recovery   | Remove deadlocks after detection                     |

### **Interview questions with answers**

**What are the four necessary conditions for deadlock?**

Mutual exclusion, hold and wait, no preemption, and circular wait.

**What is a safe state?**

A state in which at least one safe sequence exists that allows all processes to finish.

**What is the purpose of Banker's Algorithm?**

To avoid deadlocks by checking whether granting a resource request leaves the system in a safe state.

**What is the difference between deadlock prevention and avoidance?**

Prevention breaks a necessary deadlock condition. Avoidance evaluates resource requests and grants them only if the resulting state remains safe.

**Does an unsafe state always mean deadlock?**

No. It means the system cannot guarantee that all processes will finish under the assumed maximum resource demands. It does not prove that deadlock has already occurred.

**Does a cycle always mean deadlock?**

With one instance of each resource type, a cycle in the resource-allocation graph indicates deadlock. With multiple instances, a cycle alone is not sufficient.

**How does an OS recover from deadlock?**

It can terminate processes, preempt resources where safe, or roll processes back to earlier states.

**Why is circular wait prevention useful?**

A consistent resource acquisition order prevents processes from forming a circular dependency.

### **Key distinctions**

- Deadlock: Processes wait indefinitely for one another.
- Starvation: A process keeps getting denied resources or CPU time.
- Safe state: A safe completion sequence exists.
- Unsafe state: No safe completion sequence is guaranteed.
- Prevention: Stop a necessary condition.
- Avoidance: Check safety before granting resources.
- Detection: Identify deadlocks after they occur.

## **Operating Systems: Numerical Problem Solving**

We'll strengthen two areas that frequently appear in OS technical interviews:

- CPU Scheduling
- Page Replacement

I'll solve each problem step by step and explain the calculations.

# **CPU Scheduling**

First, remember these formulas.

| Metric                | Formula                         |
| --------------------- | ------------------------------- |
| Completion Time (CT)  | Time when process finishes      |
| Turnaround Time (TAT) | CT − Arrival Time               |
| Waiting Time (WT)     | TAT − Burst Time                |
| Response Time (RT)    | First Start Time − Arrival Time |

Burst time is the total CPU execution time required by a process.

### **FCFS: First Come, First Served**

Processes execute in their arrival order.

Consider:

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1      | 0            | 5          |
| P2      | 1            | 3          |
| P3      | 2            | 2          |
| P4      | 3            | 4          |

**Gantt chart**

**P1**

**P2**

**P3**

**P4**

0581014

**Calculation**

| Process | CT | TAT = CT − AT | WT = TAT − BT |
| ------- | -- | ------------- | ------------- |
| P1      | 5  | 5             | 0             |
| P2      | 8  | 7             | 4             |
| P3      | 10 | 8             | 6             |
| P4      | 14 | 11            | 7             |

Average waiting time:

(0+4+6+7)/4 = 4.25

Average turnaround time:

(5+7+8+11)/4 = 7.75

### **SJF: Shortest Job First**

SJF selects the available process with the shortest burst time.

Consider:

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1      | 0            | 7          |
| P2      | 2            | 4          |
| P3      | 4            | 1          |
| P4      | 5            | 4          |

This example uses non-preemptive SJF.

At time 0, only P1 is available. It runs until time 7.

At time 7, P2, P3, and P4 are available.

P3 has the shortest burst time, so it runs next.

Then P2 and P4 run. P2 wins the tie because it arrived first.

**Gantt chart**

P1

P3

P2

P4

0781216

**Calculation**

| Process | CT | TAT | WT |
| ------- | -- | --- | -- |
| P1      | 7  | 7   | 0  |
| P2      | 12 | 10  | 6  |
| P3      | 8  | 4   | 3  |
| P4      | 16 | 11  | 7  |

Average waiting time:

(0+6+3+7)/4 = 4

Average turnaround time:

(7+10+4+11)/ 4 = 8

### **SRTF: Shortest Remaining Time First**

SRTF is the preemptive version of SJF.

The OS selects the process with the shortest remaining execution time.

A running process is interrupted when a newly arrived process has a shorter remaining time.

Consider:

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1      | 0            | 8          |
| P2      | 1            | 4          |
| P3      | 2            | 2          |

**Execution**

- Time 0: P1 starts.
- Time 1: P2 arrives. P1 has 7 units remaining. P2 needs 4, so P1 is interrupted.
- Time 2: P3 arrives. P2 has 3 units remaining. P3 needs 2, so P2 is interrupted.
- P3 finishes at time 4.
- P2 resumes and finishes at time 7.
- P1 resumes and finishes at time 14.

**Gantt chart**

P1

P2

P3

P2

P1

0124714

| Process | CT | TAT | WT |
| ------- | -- | --- | -- |
| P1      | 14 | 14  | 6  |
| P2      | 7  | 6   | 2  |
| P3      | 4  | 2   | 0  |

Average waiting time:

(6+2+0)/3 = 2.67

Average turnaround time:

(14+6+2)/3 = 7.33

### **Round Robin**

Round Robin assigns each process a fixed CPU time called a time quantum.

When its quantum expires, the process goes to the back of the ready queue if it still needs CPU time.

Consider:

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1      | 0            | 5          |
| P2      | 0            | 3          |
| P3      | 0            | 1          |

Time quantum = 2.

**Execution**

- P1 runs from 0 to 2. Remaining time: 3.
- P2 runs from 2 to 4. Remaining time: 1.
- P3 runs from 4 to 5. It finishes.
- P1 runs from 5 to 7. Remaining time: 1.
- P2 runs from 7 to 8. It finishes.
- P1 runs from 8 to 9. It finishes.

**Gantt chart**

P1

P2

P3

P1

P2

P1

0245789

| Process | CT | TAT | WT |
| ------- | -- | --- | -- |
| P1      | 9  | 9   | 4  |
| P2      | 8  | 8   | 5  |
| P3      | 5  | 5   | 4  |

Average waiting time:

(4+5+4)/3 = 4.33

Average turnaround time:

(9+8+5)/3 = 7.33

# **Page Replacement Algorithms**

Now let's calculate page faults using FIFO, LRU, and Optimal.

A page fault occurs when a requested page is not currently present in the available page frames.

We'll use the same reference string for all three algorithms.

Reference string:

`1, 2, 3, 1, 4, 2, 5, 1`

Number of frames = 3.

### **FIFO**

FIFO removes the page that entered memory first.

| Incoming | Frame 1 | Frame 2 | Frame 3 | Result |
| -------- | ------- | ------- | ------- | ------ |
| 1        | 1       | -       | -       | Fault  |
| 2        | 1       | 2       | -       | Fault  |
| 3        | 1       | 2       | 3       | Fault  |
| 1        | 1       | 2       | 3       | Hit    |
| 4        | 4       | 2       | 3       | Fault  |
| 2        | 4       | 2       | 3       | Hit    |
| 5        | 4       | 5       | 3       | Fault  |
| 1        | 4       | 5       | 1       | Fault  |

Total page faults = 6.

Total page hits = 2.

### **LRU**

LRU removes the page that has not been used for the longest time.

| Incoming | Frame 1 | Frame 2 | Frame 3 | Result |
| -------- | ------- | ------- | ------- | ------ |
| 1        | 1       | -       | -       | Fault  |
| 2        | 1       | 2       | -       | Fault  |
| 3        | 1       | 2       | 3       | Fault  |
| 1        | 1       | 2       | 3       | Hit    |
| 4        | 1       | 4       | 3       | Fault  |
| 2        | 1       | 4       | 2       | Fault  |
| 5        | 5       | 4       | 2       | Fault  |
| 1        | 5       | 1       | 2       | Fault  |

Total page faults = 7.

Total page hits = 1.

Notice that LRU has more faults than FIFO in this example.

An algorithm does not necessarily outperform every other algorithm on every reference string.

### **Optimal**

Optimal removes the page whose next use is farthest in the future.

| Incoming | Frame 1 | Frame 2 | Frame 3 | Result |
| -------- | ------- | ------- | ------- | ------ |
| 1        | 1       | -       | -       | Fault  |
| 2        | 1       | 2       | -       | Fault  |
| 3        | 1       | 2       | 3       | Fault  |
| 1        | 1       | 2       | 3       | Hit    |
| 4        | 1       | 2       | 4       | Fault  |
| 2        | 1       | 2       | 4       | Hit    |
| 5        | 1       | 2       | 5       | Fault  |
| 1        | 1       | 2       | 5       | Hit    |

Total page faults = 5.

Total page hits = 3.

### **Compare the results**

| Algorithm | Page faults | Page hits |
| --------- | ----------- | --------- |
| FIFO      | 6           | 2         |
| LRU       | 7           | 1         |
| Optimal   | 5           | 3         |

Optimal produces the fewest faults in this example because it knows the future reference sequence.

Remember, actual operating systems cannot use perfect future knowledge.

## **Important OS numerical formulas**

| Calculation             | Formula                         |
| ----------------------- | ------------------------------- |
| Turnaround time         | CT − AT                         |
| Waiting time            | TAT − BT                        |
| Response time           | First start − AT                |
| Average waiting time    | Total WT ÷ Number of processes  |
| Average turnaround time | Total TAT ÷ Number of processes |
| Page fault rate         | Page faults ÷ Total references  |
| Page hit rate           | Page hits ÷ Total references    |

For our page replacement example:

FIFO page fault rate:

(6/8) * 100 = 75%

LRU page fault rate:

(7/8) * 100 = 87.5%

Optimal page fault rate:

(5/8) * 100 = 62.5%

## **Interview questions with answers**

**Which scheduling algorithm is preemptive, SJF or SRTF?**

SRTF. It interrupts the running process if a process with a shorter remaining time arrives.

**Which scheduling algorithm is suitable for time-sharing systems?**

Round Robin, because it gives processes repeated CPU time slices.

**Why does a very small Round Robin time quantum cause overhead?**

It causes frequent context switches.

**Which algorithm minimizes average waiting time when all processes are available together and burst times are known?**

SJF.

**Can LRU produce more page faults than FIFO?**

Yes. As our example demonstrated, LRU does not always produce fewer faults than FIFO.

**Which page replacement algorithm produces the theoretical minimum number of page faults?**

Optimal.

**What is the difference between a page hit and a page fault?**

A page hit means the requested page is already available in memory. A page fault means the requested page needs OS memory-management handling.

## **Operating Systems: Advanced Memory Management**

Let's go deeper into how an operating system loads pages, handles page faults, and decides which pages should remain in RAM.

### **Demand Paging**

Demand paging means the OS loads a page into RAM only when a process needs it.

It does not load the entire program into RAM at once.

Example:

Suppose your application has these pages:

- Page 1: Login screen
- Page 2: Dashboard
- Page 3: Reports
- Page 4: Settings

When you open the application, it might load only the pages needed for the initial screen.

When you open Reports, the OS loads the required pages if they are not already in RAM.

This reduces unnecessary memory usage.

**How demand paging works**

**Process requests a page**

**MMU checks the page table**

**Page present**

Access RAM directly

**Page absent**

Page fault occurs

**OS locates the page on storage**

**Loads page into a RAM frame and updates the page table**

**Instruction resumes**

The page fault handler performs the necessary work.

If RAM has no free frame, the OS might first remove another page using a page replacement algorithm.

Important: A page fault does not always mean the requested page is invalid. It often means the page needs to be loaded into RAM.

### **Valid and Invalid Page Table Entries**

A page table stores information about virtual pages.

One important piece of information is whether a page is currently present in physical memory.

| Page   | Present bit | Meaning              |
| ------ | ----------- | -------------------- |
| Page 0 | 1           | Available in RAM     |
| Page 1 | 1           | Available in RAM     |
| Page 2 | 0           | Not currently in RAM |
| Page 3 | 0           | Not currently in RAM |

A present bit of 0 does not automatically mean the process accessed an invalid address.

The OS checks whether the access is legitimate.

- Legitimate page not in RAM: Handle the page fault and load it.
- Invalid or unauthorized access: Raise an exception, potentially terminating the process.

### **Locality of Reference**

Locality of reference describes the tendency of programs to access a relatively small set of memory locations repeatedly or access nearby locations.

There are three important forms.

**Temporal locality**

If a program accesses something now, it is likely to access it again soon.

Example:

```
let total = 0;

for (let i = 0; i < 100; i++) {
  total += i;
}
```

The variable `total` is accessed repeatedly.

**Spatial locality**

If a program accesses one memory location, it is likely to access nearby locations soon.

Example:

```
const numbers = [10, 20, 30, 40, 50];

for (let i = 0; i < numbers.length; i++) {
  console.log(numbers[i]);
}
```

Array elements are accessed sequentially.

**Sequential locality**

Programs often execute instructions in sequence.

For example, after executing one instruction, the CPU often executes the next instruction in memory.

These patterns help explain why caches and paging systems work efficiently.

### **Working Set**

A working set is the collection of pages a process actively uses during a particular time window.

Suppose a process accesses these pages:

`1, 2, 3, 2, 1, 4, 2, 3`

Consider the most recent five references:

`2, 1, 4, 2, 3`

The working set is:

`{1, 2, 3, 4}`

There are four distinct pages.

The working set changes as the process accesses different pages.

**Why does it matter?**

Suppose a process actively needs 5 pages but receives only 2 frames.

It repeatedly removes pages that it soon needs again.

This causes frequent page faults.

If the OS gives the process enough frames to hold its working set, page faults often decrease.

### **Thrashing**

Thrashing occurs when the system spends too much time handling page faults and moving pages between RAM and storage.

The CPU spends less time executing useful application instructions.

Example:

- Process A needs 8 frames.
- Process B needs 7 frames.
- Process C needs 6 frames.
- The system has only 12 available frames for these processes.

Their combined working-set demand is 21 frames.

The system does not have enough frames to hold all three working sets.

If the processes keep replacing each other's needed pages, the system might thrash.

**Normal operation**

# **High**

Useful CPU work

# **Low**

Paging overhead

**Thrashing**

# **Low**

Useful CPU work

# **High**

Paging overhead

**How does the OS reduce thrashing?**

- Reduce the number of active processes.
- Allocate more frames to processes.
- Use working-set-based memory management.
- Monitor page-fault frequency.

### **Page Fault Frequency (PFF)**

PFF is a method for controlling memory allocation based on how frequently a process experiences page faults.

- High page-fault rate: Give the process more frames if memory is available.
- Low page-fault rate: Some frames might be taken away and allocated elsewhere.

This helps the OS balance memory usage across processes.

### **Effective Access Time (EAT)**

This is a common numerical interview topic.

Effective Access Time measures the average time required to access memory, considering page faults.

Suppose:

- Normal memory access time = 100 nanoseconds.
- Page fault probability = 0.001.
- Page fault service time = 10 milliseconds.

Convert 10 milliseconds into nanoseconds:

10 ms = 10,000,000 ns

Formula:

EAT=(1-p)* MA+p * PF

Where:

- p = Page fault probability
- MA = Normal memory access time
- PF = Page fault service time

Substitute:

EAT=(0.999 * 100)+(0.001 * 10,000,000)

EAT=99.9+10,000

10,099.9 ns

Even though the page fault probability is only 0.1%, the average access time rises sharply.

This demonstrates why page faults are expensive.

The formula assumes the page-fault service time includes the full fault-handling cost and the normal access time is accounted for separately.

### **Translation Lookaside Buffer (TLB)**

A TLB is a small, fast cache inside the memory-management hardware.

It stores recently used virtual-to-physical address translations.

Without a TLB, a memory access might require:

- One memory access to read the page table.
- Another memory access to read the actual data.

With a TLB hit, the CPU gets the translation quickly and accesses the data.

**CPU generates virtual address**

**Check TLB**

**TLB hit**

Use cached translation

**TLB miss**

Check page table

**Obtain physical address and access data**

A TLB miss is not necessarily a page fault.

- TLB miss: Translation is absent from the TLB. The page table might still contain it.
- Page fault: The requested page is not currently available in physical memory, or the access is invalid.

### **TLB numerical problem**

Suppose:

- TLB lookup time = 10 ns.
- Memory access time = 100 ns.
- TLB hit ratio = 90%.
- Assume a TLB miss requires one memory access to read the page table and one to access the data.

On a TLB hit:

10+100 = 110 ns

On a TLB miss:

10+100+100 = 210 ns

Effective access time:

EAT=(0.9 * 110)+(0.1 * 210)

EAT=99+21

120 ns

A higher TLB hit ratio generally improves memory access performance.

## **Interview questions with answers**

**What is demand paging?**

Loading a page into RAM only when a process needs it.

**What is locality of reference?**

The tendency of programs to access recently used or nearby memory locations.

**What is the working set?**

The set of distinct pages a process has accessed within a specified recent time window.

**What causes thrashing?**

Insufficient memory frames for the active working sets, resulting in excessive page faults and paging activity.

**Is a TLB miss the same as a page fault?**

No. A TLB miss means the translation is not cached in the TLB. A page fault means the requested page is not currently available in RAM or the access is invalid.

**Why is the page-fault rate important?**

A high page-fault rate increases memory-management overhead and reduces useful CPU work.

**What does the TLB cache?**

Recent virtual-to-physical address translations.

## **Operating Systems: Advanced Process Synchronization**

Let's study how multiple processes or threads coordinate when they share resources.

We'll cover:

- Mutexes and semaphores in greater depth.
- Monitors and condition variables.
- Producer-consumer problem.
- Readers-writers problem.
- Dining philosophers problem.
- Common synchronization errors.

### **Mutex**

A mutex is a locking mechanism that allows only one thread at a time to enter a protected critical section.

Example:

Two threads try to update the same bank account balance.

Initial balance = ₹1,000.

- Thread A withdraws ₹200.
- Thread B deposits ₹500.

Without synchronization, both threads might read the old balance before either writes its update.

This creates a race condition.

With a mutex:

1. Thread A locks the account.
2. Thread A reads ₹1,000 and writes ₹800.
3. Thread A unlocks the account.
4. Thread B locks the account.
5. Thread B reads ₹800 and writes ₹1,300.
6. Thread B unlocks the account.

Final balance = ₹1,300.

A mutex has ownership. The thread that locks it is responsible for unlocking it.

### **Semaphore**

A semaphore is a synchronization mechanism that uses a counter to control access to resources.

Two common operations are:

- `wait()`: Decreases the semaphore count. If no resource is available, the thread waits.
- `signal()`: Increases the semaphore count and potentially wakes a waiting thread.

Consider a system with three identical printers.

Initialize:

`semaphore = 3`

**Printer availability**

# **3**

Available printers

Printer 1

Printer 2

Printer 3

**Four processes request printers**

P1

P2

P3

P4 waits

Three processes acquire printers. The fourth waits until a printer becomes available.

When P1 finishes, it calls `signal()`. The waiting process gets an opportunity to acquire the released printer.

**Mutex vs Semaphore**

| Mutex                                 | Semaphore                                               |
| ------------------------------------- | ------------------------------------------------------- |
| Usually protects one critical section | Controls access to one or more resources                |
| Has ownership                         | No ownership requirement in the general semaphore model |
| Typically locked and unlocked         | Uses wait and signal operations                         |
| Commonly binary                       | Can be binary or counting                               |

A binary semaphore has a value of 0 or 1. However, it is not identical to a mutex because ownership rules differ.

### **Monitor**

A monitor is a higher-level synchronization construct.

It combines:

- Shared data.
- Operations that access that data.
- Mutual exclusion.
- Condition variables for waiting and signaling.

Only one thread at a time executes inside a monitor.

Think of a monitor as a protected room containing shared data and the operations that modify it.

For example, an employee management service might protect shared employee records.

```
Monitor EmployeeStore

    shared employees

    addEmployee(employee)
    updateEmployee(id, employee)
    deleteEmployee(id)

End Monitor
```

The monitor ensures that two threads do not execute its protected operations simultaneously.

Languages provide different implementations. Java has built-in monitor-style synchronization using `synchronized`.

### **Condition Variables**

A condition variable allows a thread to wait until a particular condition becomes true.

It is commonly used with a mutex.

Typical operations:

- `wait()`: Releases the associated lock while waiting, then reacquires it before returning.
- `notify()` or `signal()`: Wakes one waiting thread.
- `notifyAll()` or `broadcast()`: Wakes all waiting threads.

Example:

A thread wants to remove an item from a queue.

But the queue is empty.

Instead of continuously checking the queue, it waits on a condition variable.

When another thread adds an item, it signals the condition variable.

The waiting thread wakes up and checks the queue again.

Important: Always check the condition in a loop, not only once. A thread might wake up even though the condition is no longer true.

```
lock(mutex)

while queue is empty:
    wait(notEmpty, mutex)

remove item from queue

unlock(mutex)
```

### **Producer-Consumer Problem**

This is one of the most common OS synchronization interview problems.

There are two types of threads:

- Producer: Creates items and places them in a shared buffer.
- Consumer: Removes items from the shared buffer.

Suppose the buffer has a capacity of 3.

**Shared buffer**

**Producer**

Creates items

**Buffer**

Capacity: 3

**Consumer**

Removes items

Item A

Item B

Empty

Three problems must be prevented:

- Producer must not add items when the buffer is full.
- Consumer must not remove items when the buffer is empty.
- Producer and consumer must not corrupt the buffer by modifying it simultaneously.

**Semaphore solution**

Initialize:

```
mutex = 1
empty = 3
full = 0
```

Meaning:

- `mutex = 1`: Buffer is initially unlocked.
- `empty = 3`: Three empty slots exist.
- `full = 0`: No items are available yet.

Producer:

```
wait(empty)
wait(mutex)

add item to buffer

signal(mutex)
signal(full)
```

Consumer:

```
wait(full)
wait(mutex)

remove item from buffer

signal(mutex)
signal(empty)
```

**Understand the order.**

The producer first checks whether an empty slot exists. It then locks the buffer, adds the item, unlocks the buffer, and signals that an item is available.

The consumer follows the reverse process.

The order of operations matters. Changing it carelessly might cause deadlocks.

### **Readers-Writers Problem**

Suppose multiple threads access a shared database.

There are two types of operations:

- Reader: Reads data without modifying it.
- Writer: Changes the data.

Rules:

- Multiple readers are allowed simultaneously.
- A writer needs exclusive access.
- A reader must not read while a writer modifies the data.

Example:

**Database access**

# **3**

**Readers**

Read together

# **1**

**Writer**

Exclusive access

Readers can access the database together. A writer must wait until all active readers finish.

**One common reader-preference solution**

Initialize:

```
readCount = 0
mutex = 1
writeLock = 1
```

Reader:

```
wait(mutex)

readCount++

if readCount == 1:
    wait(writeLock)

signal(mutex)

read database

wait(mutex)

readCount--

if readCount == 0:
    signal(writeLock)

signal(mutex)
```

Writer:

```
wait(writeLock)

write database

signal(writeLock)
```

Why does the first reader lock `writeLock`?

It prevents writers from entering while readers are active.

Why does the last reader unlock it?

It allows a waiting writer to enter.

**Important limitation:** This reader-preference solution can cause writer starvation. If readers keep arriving, a writer might wait indefinitely.

Other solutions prioritize writers or provide fair access.

### **Dining Philosophers Problem**

This problem demonstrates deadlock and resource contention.

Imagine five philosophers sitting around a table.

There is one fork between each pair of philosophers.

Each philosopher needs two forks to eat.

Suppose every philosopher:

1. Picks up the fork on the left.
2. Waits for the fork on the right.

All five philosophers hold one fork and wait for another.

Nobody can eat.

This creates a deadlock.

**Why does deadlock occur?**

All four necessary conditions are present:

- Mutual exclusion: A fork is used by only one philosopher at a time.
- Hold and wait: Each philosopher holds one fork and waits for another.
- No preemption: A fork is not forcibly taken away.
- Circular wait: Each philosopher waits for a fork held by the next philosopher.

**How do we prevent it?**

One simple solution is to allow at most four philosophers to try picking up forks simultaneously.

With five forks and at most four competing philosophers, at least one philosopher can obtain two forks and eat.

Another solution is to enforce a global fork ordering. Every philosopher picks up the lower-numbered fork first, then the higher-numbered fork.

This breaks circular wait.

### **Common Synchronization Problems**

| Problem            | Meaning                                                                     |
| ------------------ | --------------------------------------------------------------------------- |
| Race condition     | Result depends on the timing of concurrent operations                       |
| Deadlock           | Threads wait indefinitely for each other                                    |
| Starvation         | A thread waits indefinitely because others keep getting resources           |
| Livelock           | Threads remain active but make no useful progress                           |
| Priority inversion | A high-priority thread waits for a resource held by a lower-priority thread |

**Priority inversion example**

- A low-priority thread locks a resource.
- A high-priority thread needs the same resource and waits.
- A medium-priority thread keeps running.
- The low-priority thread cannot run to release the lock.

The high-priority thread is indirectly delayed by the medium-priority thread.

One solution is priority inheritance. The low-priority thread temporarily receives a higher priority so it can finish and release the resource.

### **Interview questions with answers**

**What is the difference between a mutex and a semaphore?**

A mutex provides ownership-based mutual exclusion. A semaphore uses a counter to manage access to resources or coordinate threads.

**Why does the producer-consumer problem need three semaphores?**

To track empty slots, track available items, and protect the shared buffer.

**Why does the first reader lock the writer lock?**

To prevent a writer from modifying the database while readers are active.

**What is writer starvation?**

A writer waits indefinitely because new readers keep arriving and gaining access.

**How does the dining philosophers problem demonstrate deadlock?**

Each philosopher holds one resource and waits for another, creating circular wait.

**What is livelock?**

Threads keep responding to each other but fail to make useful progress.

**What is priority inversion?**

A high-priority thread gets delayed because a lower-priority thread holds a resource it needs.

## **Operating Systems: Advanced Deadlock Numericals**

Let's strengthen deadlock avoidance and detection through numerical problems.

We'll cover:

- Safe state calculations.
- Banker's Algorithm.
- Resource request validation.
- Deadlock detection.
- Deadlock recovery.

### **Safe state and unsafe state**

A system is in a safe state if it has at least one safe sequence in which every process can finish using the available resources and resources released by completed processes.

A system is in an unsafe state if no safe sequence exists under the declared maximum resource requirements.

Important distinction:

An unsafe state does not necessarily mean a deadlock has already occurred.

### **Banker's Algorithm: Complete numerical problem**

Suppose a system has five processes and three resource types.

Resource types:

- A = Printers
- B = Scanners
- C = Tape drives

Total resources:

A=10,B=5, C=7 

Allocation matrix:

| Process | A | B | C |
| ------- | - | - | - |
| P0      | 0 | 1 | 0 |
| P1      | 2 | 0 | 0 |
| P2      | 3 | 0 | 2 |
| P3      | 2 | 1 | 1 |
| P4      | 0 | 0 | 2 |

Maximum requirement matrix:

| Process | A | B | C |
| ------- | - | - | - |
| P0      | 7 | 5 | 3 |
| P1      | 3 | 2 | 2 |
| P2      | 9 | 0 | 2 |
| P3      | 2 | 2 | 2 |
| P4      | 4 | 3 | 3 |

**Step: Calculate available resources**

First, calculate the total allocated resources.

| Resource | Total | Allocated | Available |
| -------- | ----- | --------- | --------- |
| A        | 10    | 7         | 3         |
| B        | 5     | 2         | 3         |
| C        | 7     | 5         | 2         |

Therefore:

Available=(3,3,2)

**Step: Calculate the Need matrix**

Formula:

Need=Maximum-Allocation

For P0:

(7,5,3)-(0,1,0)=(7,4,3)

Calculate the remaining processes similarly.

| Process | A | B | C |
| ------- | - | - | - |
| P0      | 7 | 4 | 3 |
| P1      | 1 | 2 | 2 |
| P2      | 6 | 0 | 0 |
| P3      | 0 | 1 | 1 |
| P4      | 4 | 3 | 1 |

**Step: Find a safe sequence**

Initially:

Work=(3,3,2)

A process can finish if:

Need <= Work

Check each process.

| Process | Need    | Available Work | Can finish? |
| ------- | ------- | -------------- | ----------- |
| P0      | (7,4,3) | (3,3,2)        | No          |
| P1      | (1,2,2) | (3,3,2)        | Yes         |
| P2      | (6,0,0) | (3,3,2)        | No          |
| P3      | (0,1,1) | (3,3,2)        | Yes         |
| P4      | (4,3,1) | (3,3,2)        | No          |

Choose P1 first.

When P1 finishes, it releases its allocated resources:

Work=(3,3,2)+(2,0,0)

Work=(5,3,2)

Now P3 can finish.

Work=(5,3,2)+(2,1,1)

Work=(7,4,3)

Now P4 can finish.

Work=(7,4,3)+(0,0,2)

Work=(7,4,5)

Now P0 can finish.

Work=(7,4,5)+(0,1,0)

Work=(7,5,5)

Finally, P2 can finish.

Work=(7,5,5)+(3,0,2)

Work=(10,5,7)

Safe state

One safe sequence is:

P1 -> P3 -> P4 ->  P0 -> P2

All five processes can finish.

### **Banker's Algorithm: Resource request problem**

Now suppose P1 makes a new request:

Request_1=(1,0,2)

Should the OS grant it?

The OS checks three conditions.

**Check whether the request exceeds the process's remaining need.**

P1's Need:

Need_1=(1,2,2)

Request:

(1,0,2)<=(1,2,2)

Condition satisfied.

**Check whether enough resources are available.**

Current Available:

(3,3,2)

Request:

(1,0,2)<=(3,3,2)

Condition satisfied.

**Temporarily allocate the resources and check safety.**

New Available:

(3,3,2)-(1,0,2)

Available=(2,3,0)

New P1 allocation:

(2,0,0)+(1,0,2)=(3,0,2)

New P1 Need:

(1,2,2)-(1,0,2)=(0,2,0)

Updated matrices:

| Process | New Need A,B,C |
| ------- | -------------- |
| P0      | (7,4,3)        |
| P1      | (0,2,0)        |
| P2      | (6,0,0)        |
| P3      | (0,1,1)        |
| P4      | (4,3,1)        |

Initial Work:

(2,3,0)

P1 can finish because:

(0,2,0)<=(2,3,0)

After P1 finishes:

Work=(2,3,0)+(3,0,2)=(5,3,2)

P3 can finish:

Work=(5,3,2)+(2,1,1)=(7,4,3)

P4 can finish:

Work=(7,4,3)+(0,0,2)=(7,4,5)

P0 can finish:

Work=(7,4,5)+(0,1,0)=(7,5,5)

P2 can finish:

Work=(7,5,5)+(3,0,2)=(10,5,7)

All processes finish.

Request granted

The request is safe, so the OS grants it.

Remember: The OS checks safety before making a resource allocation permanent.

### **Deadlock Detection**

Banker's Algorithm is used for deadlock avoidance when maximum resource requirements are known.

Deadlock detection is different. It checks whether a deadlock already exists.

For systems with multiple instances of resource types, a detection algorithm uses:

- Available matrix.
- Allocation matrix.
- Request matrix.

Here, Request represents the resources a process currently needs to proceed, not its maximum future requirement.

Consider this example.

Available:

(0,0)

Allocation:

| Process | A | B |
| ------- | - | - |
| P0      | 1 | 0 |
| P1      | 0 | 1 |

Current Request:

| Process | A | B |
| ------- | - | - |
| P0      | 0 | 1 |
| P1      | 1 | 0 |

P0 holds A and needs B.

P1 holds B and needs A.

Neither process can proceed.

**Resource dependency**

P0

Waiting for B

P1 holds B

P1 waits for A

P0 holds A

Deadlock detected

Both processes remain unfinished.

### **Deadlock recovery**

Once the OS detects a deadlock, it needs to recover.

Common approaches:

**Terminate processes**

- Terminate all deadlocked processes.
- Or terminate one process at a time until the deadlock disappears.

**Resource preemption**

Take a resource from one process and give it to another, where the resource and application semantics permit it.

**Rollback**

Restore a process to a previous safe checkpoint and restart it later.

When selecting a process to terminate or roll back, the OS considers factors such as:

- Process priority.
- Work already completed.
- Resources currently held.
- Cost of restarting the process.

## **Interview questions with answers**

**What is the difference between deadlock avoidance and detection?**

Avoidance checks whether granting a request keeps the system safe. Detection checks whether a deadlock already exists.

**What is a safe sequence?**

An execution order in which every process can complete using the available resources and resources released by previously completed processes.

**Does an unsafe state always mean deadlock?**

No. It means the system cannot guarantee that all processes will finish under their declared maximum requirements.

**What are the three checks for a Banker's Algorithm resource request?**

- Request must not exceed the process's remaining Need.
- Request must not exceed Available resources.
- Temporary allocation must leave the system in a safe state.

**What is the difference between Need and Request?**

Need is the maximum remaining resource requirement. Request is the resource amount currently being requested.

**Can deadlock detection use the Banker's Algorithm Need matrix?**

Not directly. The standard multiple-instance deadlock detection algorithm uses the current Request matrix, Allocation, and Available resources.

## **Operating Systems: Kernel Architecture, Protection and System Calls**

We've covered processes, threads, scheduling, memory management, synchronization, deadlocks, filesystems, and I/O.

Now let's strengthen three important foundations that often appear in technical interviews.

- Kernel architecture
- Memory and process protection
- System calls and interrupts

### **Kernel architecture**

The kernel is the core part of an operating system. It manages hardware resources and provides services to programs.

There are different ways to design a kernel.

**Monolithic kernel**

Most OS services run inside kernel space.

These include:

- Process management
- Memory management
- Device drivers
- Filesystem management
- Networking

Examples include Linux and traditional Unix systems.

Advantages:

- Fast communication between kernel components.
- Fewer communication boundaries.

Disadvantages:

- A faulty kernel component can crash the entire system.
- A large kernel is harder to maintain.

**Microkernel**

Only essential services run inside the kernel.

Other services, such as device drivers and filesystem services, run as separate user-space processes.

Examples include MINIX 3 and QNX.

Advantages:

- Better isolation between services.
- Smaller kernel.
- Easier to isolate some component failures.

Disadvantages:

- More communication between components.
- Additional communication overhead can affect performance.

**Hybrid kernel**

Combines design ideas from monolithic and microkernel architectures.

Examples include Windows NT-family systems and Apple's XNU kernel.

Some services run in kernel space for performance, while the design also uses modular components and other microkernel-inspired ideas.

**Comparison**

| Feature       | Monolithic                               | Microkernel                | Hybrid            |
| ------------- | ---------------------------------------- | -------------------------- | ----------------- |
| Kernel size   | Generally large                          | Small                      | Varies            |
| Services      | Mostly kernel space                      | Many in user space         | Mixed             |
| Communication | Mostly direct calls                      | Message passing            | Mixed             |
| Isolation     | Less isolation between kernel components | Stronger service isolation | Depends on design |
| Example       | Linux                                    | MINIX 3                    | Windows NT        |

Interview point: Linux is generally classified as a monolithic kernel with modular capabilities. Do not classify it as a microkernel simply because it supports loadable modules.

### **User space vs kernel space**

Modern operating systems separate memory and execution privileges into different protection domains.

**User space**

Applications run with restricted privileges.

Examples:

- Chrome
- VS Code
- Node.js applications
- Text editors

**Kernel space**

The kernel runs with higher privileges.

It has controlled access to hardware and protected memory.

**User space**

Chrome

VS Code

Node.js

Restricted privileges

System call interface

**Kernel space**

Process manager

Memory manager

Device drivers

Privileged execution

**Hardware**

CPU, RAM, disks, network devices

Why is this separation necessary?

Suppose a normal application has unrestricted access to memory.

It might overwrite memory belonging to another application or the OS itself.

Protection mechanisms prevent this kind of unauthorized access.

### **Memory protection**

Memory protection ensures that one process cannot access another process's protected memory without permission.

The OS and hardware work together to enforce this.

Important mechanisms include:

**Virtual memory**

Each process gets its own virtual address space.

A process works with virtual addresses. Hardware translates them into physical addresses.

**Page-level protection**

Page table entries contain permission information.

Typical permissions include:

- Read
- Write
- Execute

Example:

| Memory page    | Read | Write | Execute |
| -------------- | ---- | ----- | ------- |
| Program code   | Yes  | No    | Yes     |
| Data           | Yes  | Yes   | No      |
| Read-only data | Yes  | No    | No      |

These are illustrative permissions. Actual page permissions depend on the OS, architecture, and program.

**NX bit / DEP**

The No-Execute bit marks a memory page as non-executable.

This helps prevent an attacker from executing code stored in data regions.

Windows calls its related protection Data Execution Prevention (DEP).

**ASLR**

Address Space Layout Randomization changes where important memory regions are placed.

It makes memory addresses less predictable.

For example, the location of a stack or shared library might differ between program executions.

ASLR makes certain memory-exploitation attacks harder.

### **Process isolation**

Each process normally gets its own virtual address space.

Consider two applications:

- Process A stores a value at virtual address `0x1000`.
- Process B also uses virtual address `0x1000`.

These virtual addresses do not necessarily refer to the same physical memory.

The MMU and page tables translate each process's virtual addresses according to its own mappings.

This is why one process normally cannot directly read or modify another process's memory.

Shared memory is an intentional exception. The OS can map selected physical memory into multiple processes.

### **System calls**

A system call is a controlled mechanism through which a user-space program requests a service from the kernel.

Examples:

| System call category | Examples                                 |
| -------------------- | ---------------------------------------- |
| Process management   | `fork()`, `execve()`, `wait()`           |
| File management      | `open()`, `read()`, `write()`, `close()` |
| Memory management    | `mmap()`, `munmap()`                     |
| Device management    | Device-specific operations               |
| Communication        | `socket()`, `send()`, `recv()`           |

Let's understand a file-reading example in Linux.

```
int fd = open("data.txt", O_RDONLY);

char buffer[100];

int bytes = read(fd, buffer, 100);

close(fd);
```

What happens?

- `open()` requests access to the file.
- The kernel checks permissions and obtains a file descriptor.
- `read()` requests file data.
- The kernel obtains the data through the filesystem and storage subsystem, potentially using cached data.
- `close()` releases the file descriptor.

The program does not directly control the disk hardware.

The kernel manages the operation.

### **System call vs API**

These terms are related but different.

An API is an interface provided to programmers.

A system call is an interface for requesting a kernel service.

For example, in Linux:

```
printf("Hello");
```

`printf()` is a C library function, not a system call.

It formats output and typically uses a lower-level write operation to send data to standard output.

Similarly, Node.js provides APIs such as:

```
import { readFile } from "node:fs/promises";

const data = await readFile("data.txt", "utf8");
```

This is a Node.js API.

Node.js and its runtime use lower-level operating-system interfaces to perform the file operation.

### **Interrupts**

An interrupt is a signal that causes the CPU to pause its current execution flow and handle an event.

Interrupts are important for efficient hardware interaction.

Example:

A keyboard generates an event when you press a key.

The hardware signals the processor. The OS handles the event and makes the input available to the appropriate application.

There are different types.

**Hardware interrupts**

Generated by hardware devices.

Examples:

- Keyboard input
- Network card events
- Timer events
- Disk I/O completion

**Software interrupts**

Triggered through software mechanisms. Their exact meaning varies by architecture.

System-call entry is sometimes implemented using a software interrupt instruction, although modern systems often use dedicated instructions.

**Exceptions**

Generated by the CPU when an instruction encounters a special condition.

Examples:

- Division by zero
- Invalid memory access
- Breakpoints

### **Interrupt vs polling**

| Interrupt                               | Polling                                            |
| --------------------------------------- | -------------------------------------------------- |
| Device signals when attention is needed | CPU repeatedly checks device status                |
| Avoids constant checking                | Repeated checking consumes CPU time                |
| Efficient for many asynchronous events  | Useful when frequent status checks are appropriate |

Example:

Imagine waiting for a network packet.

With interrupt-driven I/O, the network device notifies the CPU when an event needs attention.

With polling, the CPU repeatedly checks whether a packet has arrived.

### **Interrupt handling process**

A simplified sequence:

1. A hardware device generates an interrupt.
2. The CPU receives the interrupt.
3. The CPU saves the necessary execution state.
4. The OS transfers control to the appropriate interrupt handler.
5. The handler processes or acknowledges the event.
6. The CPU resumes interrupted execution when appropriate.

The exact sequence depends on the CPU architecture and OS.

## **Important interview questions with answers**

**What is the difference between a monolithic kernel and a microkernel?**

A monolithic kernel runs most OS services in kernel space. A microkernel keeps the kernel small and moves many services into user space.

**Why does an OS separate user space and kernel space?**

To restrict application privileges and protect the kernel and other processes from unauthorized access.

**What is ASLR?**

Address Space Layout Randomization changes memory layout locations to make exploitation less predictable.

**What is the NX bit?**

A hardware-supported page protection feature that marks memory as non-executable.

**Is&#x20;**`printf()`**&#x20;a system call?**

No. It is a C library function that typically uses a system call such as `write()` to output data.

**Is a system call the same as a function call?**

No. A normal function call transfers control within a program or runtime. A system call requests a privileged kernel service.

**What is the difference between an interrupt and an exception?**

An interrupt generally comes from an external event, while an exception is generated by the CPU during instruction execution.

**Can two processes use the same virtual address?**

Yes. Each process has its own virtual address space, so identical virtual addresses can map to different physical memory.

## **Operating Systems: Comprehensive Interview Assessment**

# **Core Operating System Concepts**

### **What is an operating system?**

An operating system is system software that manages computer hardware and provides services to applications.

Its main responsibilities include:

- Process management
- Memory management
- File management
- Device management
- Security and access control
- Resource allocation

Examples include Windows, Linux, macOS, Android, and iOS.

### **What happens when you open an application?**

Suppose you open VS Code.

1. The OS receives the request to launch the application.
2. It creates a process.
3. It allocates virtual memory.
4. It loads the required executable code and libraries.
5. It creates the required threads.
6. The CPU scheduler gives the process or its threads CPU time.
7. The application starts executing.

The OS continues managing its resources while it runs.

### **What is the difference between user mode and kernel mode?**

| User mode                                           | Kernel mode                       |
| --------------------------------------------------- | --------------------------------- |
| Restricted privileges                               | Privileged execution              |
| Runs applications                                   | Runs kernel code                  |
| Cannot directly access protected hardware resources | Has controlled access to hardware |
| Uses system calls to request OS services            | Handles system calls              |

A system call provides a controlled transition from user mode to kernel mode.

### **What is the difference between a program and a process?**

A program is a set of instructions stored on storage.

A process is an executing instance of a program with its own resources and execution state.

For example, opening two browser instances might create multiple processes, depending on the browser architecture.

# **Processes and Threads**

### **What is the difference between a process and a thread?**

| Process                                      | Thread                                      |
| -------------------------------------------- | ------------------------------------------- |
| Has its own virtual address space            | Shares its process address space            |
| Owns process-level resources                 | Uses process resources                      |
| Has one or more threads                      | Represents an execution path                |
| Process creation generally has more overhead | Thread creation generally has less overhead |

Each thread has its own stack, registers, and execution state.

Threads within the same process share resources such as code, heap memory, and open files.

### **What is context switching?**

Context switching occurs when the CPU stops executing one process or thread and switches to another.

The OS saves the current execution state and restores the next execution state.

Example:

- Thread A is running.
- Its time quantum expires.
- The OS saves Thread A's state.
- The scheduler selects Thread B.
- The CPU resumes Thread B.

Context switching has overhead because saving and restoring execution state takes time.

### **What is the difference between concurrency and parallelism?**

Concurrency means multiple tasks make progress over overlapping periods.

Parallelism means multiple tasks execute simultaneously on different processing units or cores.

A single-core CPU supports concurrency through scheduling, but it does not execute two ordinary instruction streams simultaneously on that core.

### **What is the difference between a zombie process and an orphan process?**

Zombie process:

- The process has terminated.
- Its parent has not yet collected its exit status.
- A small process-table entry remains.

Orphan process:

- Its parent terminates before it.
- It is adopted by an appropriate system process or subreaper on Unix-like systems.

A zombie has already finished. An orphan is still running or otherwise not yet terminated.

# **CPU Scheduling**

### **Compare the main CPU scheduling algorithms.**

| Algorithm   | Preemptive? | Main idea                           |
| ----------- | ----------- | ----------------------------------- |
| FCFS        | No          | First arrival runs first            |
| SJF         | No          | Shortest burst runs first           |
| SRTF        | Yes         | Shortest remaining time runs first  |
| Round Robin | Yes         | Fixed time quantum                  |
| Priority    | Either      | Highest-priority process runs first |

Important interview points:

- FCFS can cause the convoy effect.
- SJF minimizes average waiting time when all processes are available together and burst times are known.
- SRTF is the preemptive version of SJF.
- Round Robin is suitable for time-sharing systems.
- Priority scheduling can cause starvation.
- Aging helps prevent starvation by gradually increasing waiting processes' priorities.

### **Numerical problem: FCFS**

Given:

| Process | Arrival Time | Burst Time |
| ------- | ------------ | ---------- |
| P1      | 0            | 4          |
| P2      | 1            | 3          |
| P3      | 2            | 2          |

Execution order:

P1 → P2 → P3

Gantt chart:

P1

P2

P3

0479

| Process | CT | TAT | WT |
| ------- | -- | --- | -- |
| P1      | 4  | 4   | 0  |
| P2      | 7  | 6   | 3  |
| P3      | 9  | 7   | 5  |

Formulas:

TAT=CT-AT

WT=TAT-BT

Average waiting time:

(0+3+5)/3 =2.67

Average turnaround time:

(4+6+7)/3 = 5.67

### **What is response time?**

Response time is the time between a process arriving and receiving CPU time for the first time.

RT=First Start Time-Arrival Time

For the FCFS example:

| Process | First Start | Arrival | Response Time |
| ------- | ----------- | ------- | ------------- |
| P1      | 0           | 0       | 0             |
| P2      | 4           | 1       | 3             |
| P3      | 7           | 2       | 5             |

Average response time:

(0+3+5)/3 = 2.67

# **Memory Management**

### **What is virtual memory?**

Virtual memory gives each process its own virtual address space.

The MMU translates virtual addresses into physical addresses using page tables and related hardware structures.

It allows processes to operate independently of the exact physical memory layout.

### **What is paging?**

Paging divides virtual memory into fixed-size pages and physical memory into fixed-size frames.

Pages are mapped to frames through page tables.

For example:

- Page size = 4 KB.
- A process needs 12 KB.
- It needs three pages.
- Those pages might occupy three non-contiguous physical frames.

Paging avoids external fragmentation caused by requiring an entire process to occupy one contiguous physical memory region.

### **What is a page fault?**

A page fault occurs when a process accesses a page that is not currently available in physical memory, or when the access violates memory permissions.

For a valid page that is absent from RAM:

1. The CPU detects the missing mapping.
2. Control transfers to the OS page-fault handler.
3. The OS locates the page.
4. It obtains a free frame or replaces another page.
5. It updates the page table.
6. The instruction resumes.

An invalid memory access is handled differently and might cause a process exception.

### **What is the difference between internal and external fragmentation?**

Internal fragmentation:

Unused space inside an allocated memory block.

External fragmentation:

Free memory exists, but it is divided into small non-contiguous blocks.

Example of external fragmentation:

**Physical memory**

Process A

Free 10 KB

Process B

Free 10 KB

Process C

Free 10 KB

Total free memory is 30 KB, but a contiguous 25 KB block is unavailable.

Paging largely eliminates external fragmentation in ordinary page allocation, although internal fragmentation can remain.

### **Numerical problem: LRU page replacement**

Reference string:

`1, 2, 3, 1, 4, 2`

Frames = 3.

| Page | Frame 1 | Frame 2 | Frame 3 | Result |
| ---- | ------- | ------- | ------- | ------ |
| 1    | 1       | -       | -       | Fault  |
| 2    | 1       | 2       | -       | Fault  |
| 3    | 1       | 2       | 3       | Fault  |
| 1    | 1       | 2       | 3       | Hit    |
| 4    | 1       | 4       | 3       | Fault  |
| 2    | 1       | 4       | 2       | Fault  |

At the fifth reference, page 2 is the least recently used page. It gets replaced by page 4.

Total faults = 5.

Total hits = 1.

### **What is thrashing?**

Thrashing occurs when a system spends excessive time handling page faults and swapping pages rather than executing useful application instructions.

It often happens when active processes do not have enough frames for their working sets.

# **Process Synchronization**

### **What is a race condition?**

A race condition occurs when concurrent operations access shared state and the result depends on their execution timing.

Example:

Two threads read a shared counter with value 5.

- Thread A reads 5.
- Thread B reads 5.
- Thread A writes 6.
- Thread B writes 6.

Expected result after two increments = 7.

Actual result = 6.

One update is lost.

### **What is a critical section?**

A critical section is the part of a program that accesses shared resources and needs appropriate synchronization.

A correct critical-section solution aims to provide:

- Mutual exclusion.
- Progress.
- Bounded waiting.

### **What is the difference between a mutex and a semaphore?**

A mutex generally allows one thread to own a lock at a time.

A semaphore uses a counter to control resource access or coordinate execution.

A counting semaphore is useful when several identical resources exist.

### **What are the four necessary conditions for deadlock?**

All four must hold simultaneously:

- Mutual exclusion.
- Hold and wait.
- No preemption.
- Circular wait.

Breaking any one of these conditions prevents deadlock.

### **What is the difference between deadlock, starvation, and livelock?**

| Condition  | Meaning                                                |
| ---------- | ------------------------------------------------------ |
| Deadlock   | Processes wait indefinitely for one another            |
| Starvation | A process never gets the resource or CPU time it needs |
| Livelock   | Processes remain active but make no useful progress    |

### **Banker's Algorithm numerical question**

Suppose:

Available=(3,3,2)

A process requires:

Need=(2,2,1)

Can it finish?

Check each resource:

(2,2,1) <= (3,3,2)

Yes.

The process can finish with the currently available resources.

If its current allocation is:

Allocation=(1,0,2)

It releases those resources after finishing:

Work=(3,3,2)+(1,0,2)

Work=(4,3,4)

This demonstrates one step in the safety algorithm.

# **File Systems and I/O**

### **What is a file descriptor?**

A file descriptor is a small integer used by a process to refer to an open file or another I/O resource on Unix-like systems.

Standard descriptors:

| Number | Name   | Purpose         |
| ------ | ------ | --------------- |
| 0      | stdin  | Standard input  |
| 1      | stdout | Standard output |
| 2      | stderr | Standard error  |

For example, a terminal application reads input through stdin and displays normal output through stdout.

### **What is the difference between buffering and caching?**

Buffering temporarily holds data while it is transferred between components or while data arrives in different-sized pieces.

Caching stores data so future accesses are faster.

Example:

- Buffering: Temporarily collecting data before writing it to a disk.
- Caching: Keeping recently accessed file data in memory.

### **What is DMA?**

Direct Memory Access allows certain devices to transfer data to or from RAM with less direct CPU involvement in the data transfer.

The CPU configures the transfer. The DMA-capable hardware performs it. The device or DMA controller typically signals completion.

### **What is the difference between interrupts and polling?**

Interrupts notify the CPU when an event needs attention.

Polling requires the CPU or software to repeatedly check the device's status.

### **What is the difference between FCFS and SSTF disk scheduling?**

FCFS services disk requests in arrival order.

SSTF services the request closest to the current disk head position.

SSTF often reduces seek movement but can starve requests that are far away.

# **Kernel and System Calls**

### **What is the difference between monolithic and microkernel architecture?**

A monolithic kernel runs most OS services in kernel space.

A microkernel keeps only essential functionality in kernel space and runs many other services in user space.

Examples:

- Linux: Monolithic, modular kernel.
- MINIX 3: Microkernel.
- Windows NT family: Hybrid architecture.

### **Is&#x20;**`printf()`**&#x20;a system call?**

No.

`printf()` is a C library function. It typically uses a lower-level system call such as `write()` to send output.

### **What is the difference between a system call and an interrupt?**

A system call is a deliberate request from a program for an OS service.

An interrupt is an event that causes the CPU to transfer control to an interrupt handler.

System-call entry uses a controlled hardware-supported transition. Modern architectures often use dedicated instructions rather than ordinary hardware device interrupts.

### **What is the difference between a TLB miss and a page fault?**

A TLB miss means the virtual-to-physical translation is absent from the TLB.

The OS or hardware can obtain it from the page table.

A page fault means the requested page is not currently available in physical memory or the memory access is invalid.

A TLB miss does not necessarily cause a page fault.

# **Real-world scenario questions**

### **Your application suddenly becomes slow. How would you investigate it from an OS perspective?**

Check:

- CPU utilization.
- Memory consumption.
- Page-fault frequency.
- Disk I/O activity.
- Thread count and process states.
- Network activity.
- Whether the application is blocked waiting for I/O.

For example, high CPU usage might indicate CPU-bound work. High paging activity might indicate memory pressure.

Do not assume every slowdown is a CPU problem.

### **Two threads update the same employee record. What problem might occur?**

A race condition.

Both threads might read the same old record and overwrite each other's updates.

Solutions include:

- Mutex locks.
- Database transactions.
- Atomic operations where appropriate.
- Version checks or optimistic concurrency control.

### **A process is waiting for a file to load. Is it Ready or Blocked?**

Blocked or Waiting.

It is waiting for an I/O operation to complete, not waiting for CPU time.

Once the I/O completes, it becomes Ready.

### **Your computer has enough total free memory, but an allocation requiring one large contiguous block fails. Why?**

External fragmentation might be the reason in a contiguous allocation system.

The free memory is split into smaller blocks.

Paging-based virtual memory generally avoids this requirement for ordinary process memory allocations, though large contiguous physical allocations can still be difficult.

### **Why does increasing the number of threads sometimes reduce performance?**

Because of:

- Context-switching overhead.
- Lock contention.
- Increased memory consumption.
- CPU oversubscription.
- Synchronization overhead.

More threads do not automatically mean more parallelism or better performance.

# **Final OS Interview Revision**

These are the concepts you should be able to explain without looking at notes.

| Topic              | Essential concept                      |
| ------------------ | -------------------------------------- |
| OS                 | Resource management                    |
| Kernel             | Core OS component                      |
| System call        | User program requests kernel service   |
| Process            | Executing program                      |
| Thread             | Execution path within a process        |
| Context switch     | Switching execution state              |
| Scheduling         | Selecting the next process or thread   |
| Paging             | Fixed-size virtual memory pages        |
| Virtual memory     | Process-specific virtual address space |
| Page fault         | Missing page or invalid memory access  |
| TLB                | Cache of address translations          |
| Thrashing          | Excessive paging activity              |
| Mutex              | Ownership-based mutual exclusion       |
| Semaphore          | Counter-based synchronization          |
| Deadlock           | Indefinite resource waiting            |
| Banker's Algorithm | Deadlock avoidance                     |
| DMA                | Hardware-assisted memory transfer      |
| Interrupt          | Event-driven CPU notification          |
| File descriptor    | Reference to an open resource          |
| Monitor            | Higher-level synchronization construct |
| ASLR               | Randomizes memory layout               |
