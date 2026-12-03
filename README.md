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



## **DBMS: Fundamentals and Database Architecture**

Let's start from zero. First, understand why databases exist and what problem a DBMS solves.

### **What is data?**

Data means raw facts or information.

For an employee management system, data might look like this:

| Employee ID | Name  | Department  | Salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 60000  |
| 102         | Priya | HR          | 45000  |
| 103         | Arjun | Engineering | 55000  |

Each value is data. Together, these records form useful information about employees.

### **What is a database?**

A database is an organized collection of data stored so that you can access, manage, update and retrieve it efficiently.

For example, an employee database stores:

- Employee details
- Department information
- Salary records
- Attendance details
- Project assignments

Without a database, an application might store information in ordinary files such as text files or spreadsheets. As the application grows, managing those files becomes difficult.

### **What is a DBMS?**

DBMS stands for Database Management System.

A DBMS is software that helps you create, store, retrieve, update and manage data in a database.

Think of it this way:

- Database = The organized collection of data.
- DBMS = The software that manages that data.

Examples:

**MySQL**

Relational database management system.

**PostgreSQL**

Relational database management system.

**Oracle Database**

Relational database management system.

**MongoDB**

Document-oriented database system.

### **Why do we need a DBMS?**

Suppose an employee management application has 10,000 employees.

You need to:

- Add a new employee.
- Find an employee using their ID.
- Update an employee's salary.
- Delete an employee who left.
- Prevent unauthorized users from accessing salary information.
- Ensure two users updating the same record do not accidentally overwrite each other's changes.

A DBMS provides features to handle these operations.

Important responsibilities include:

| Responsibility    | What it means                         |
| ----------------- | ------------------------------------- |
| Data storage      | Stores data in an organized way       |
| Data retrieval    | Finds requested records               |
| Data manipulation | Inserts, updates and deletes records  |
| Security          | Controls access to data               |
| Integrity         | Enforces rules to keep data valid     |
| Concurrency       | Handles multiple users accessing data |
| Recovery          | Helps restore data after failures     |
| Transactions      | Groups operations into reliable units |

### **What is an RDBMS?**

RDBMS stands for Relational Database Management System.

It is a type of DBMS that stores data in tables and establishes relationships between those tables.

For example, instead of storing everything in one large table, we can create separate tables.

**Employees table**

| Employee ID | Name  | Department ID |
| ----------- | ----- | ------------- |
| 101         | Ravi  | 10            |
| 102         | Priya | 20            |
| 103         | Arjun | 10            |

**Departments table**

| Department ID | Department Name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |

The Department ID connects the two tables.

This relationship helps avoid repeating department names in every employee record.

Examples of RDBMS:

- MySQL
- PostgreSQL
- Oracle Database
- Microsoft SQL Server

### **DBMS vs RDBMS**

| DBMS                                          | RDBMS                                      |
| --------------------------------------------- | ------------------------------------------ |
| General database management system            | Relational database management system      |
| Can use different data models                 | Uses the relational model                  |
| Relationships depend on the data model        | Relationships are represented through keys |
| May or may not support relational constraints | Supports relational constraints            |

Important: An RDBMS is a type of DBMS. The two terms are not competing categories.

## **How does an application communicate with a database?**

Consider your Vue employee management application.

When you click "View Employees", the flow looks like this:

**Vue frontend**

User clicks View Employees

**Backend server**

Receives the API request

**DBMS**

Executes the SQL query

**Database**

Returns employee records

For example, the backend sends this SQL query:

```
SELECT * FROM Employees;
```

The DBMS executes the query and returns the matching records.

The backend then sends the results to your Vue frontend, usually as JSON.

Remember: Vue does not normally connect directly to the database. A backend service handles database communication.

## **Database architecture**

Now let's understand how a DBMS organizes its internal structure.

A traditional DBMS architecture has three levels.

**External Level**

What each user or application sees

**Conceptual Level**

The overall logical structure of the database

**Internal Level**

How data is physically stored

### **External level**

This is the user-facing view of the database.

Different users see different portions of the same database.

Example:

- HR sees employee names, departments and salaries.
- A team manager sees employee names and project assignments.
- An employee sees their own profile.

They do not need access to every piece of information.

### **Conceptual level**

This describes the complete logical structure of the database.

It defines:

- Tables
- Columns
- Relationships
- Constraints
- Data types

For example:

```
Employees
---------
employee_id
name
salary
department_id

Departments
-----------
department_id
department_name
```

It describes how the data is organized, not where the database stores the actual bytes.

### **Internal level**

This describes how the DBMS physically stores and accesses data.

It involves:

- Data files
- Storage blocks
- Index structures
- Record organization
- Access paths

For example, the DBMS might use an index to locate an employee record without scanning every row.

### **Data independence**

This is an important interview concept.

Data independence means changing one level of the database without requiring changes at the next higher level.

There are two types.

**Physical data independence**

You change the physical storage without changing the logical database structure.

Example:

- You add an index to improve query performance.
- You change how database files are organized.
- Your application continues using the same tables and SQL queries.

**Logical data independence**

You change the logical database structure without requiring changes to user views or application programs.

Example:

- You add a new column to an employee table.
- Existing application features continue working because their views and queries remain compatible.

Logical data independence is generally harder to achieve than physical data independence.

## **Interview questions with answers**

**What is the difference between a database and a DBMS?**

A database is an organized collection of data. A DBMS is the software used to manage that data.

**Is every RDBMS a DBMS?**

Yes. RDBMS is a specialized type of DBMS based on the relational model.

**What is the main purpose of the three-schema architecture?**

It separates user views, the logical database structure and physical storage. This separation supports data abstraction and data independence.

**Which type of data independence allows you to add an index without changing application queries?**

Physical data independence.

**Which type is harder to achieve?**

Logical data independence, because changes to the logical structure can affect user views and application programs.

## **Check your understanding**

Read each question and its answer.

**What happens when you add an index to a database table?**

Answer: The physical storage and access structures change. The logical table structure remains the same.

**Can two users see different views of the same database?**

Answer: Yes. The external level supports different views based on user roles and requirements.

**Does the Vue frontend usually execute SQL queries directly against the database?**

Answer: No. The backend usually communicates with the DBMS and sends the results to Vue.

## **DBMS: The Relational Model**

In the previous lesson, we learned that an RDBMS stores data in tables and connects those tables through relationships.

Now let's understand how those tables work.

### **What is the relational model?**

The relational model is a way of organizing data into tables called relations.

Each table contains:

- Rows representing individual records.
- Columns representing attributes of those records.
- Relationships connecting records across tables.

Consider an employee database.

**Employees table**

| employee_id | name  | age | department_id |
| ----------- | ----- | --- | ------------- |
| 101         | Ravi  | 25  | 10            |
| 102         | Priya | 28  | 20            |
| 103         | Arjun | 26  | 10            |
| 104         | Sneha | 30  | 30            |

**Departments table**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |
| 30            | Finance         |

### **Understand the terminology**

| Term        | Meaning                         | Example                        |
| ----------- | ------------------------------- | ------------------------------ |
| Relation    | A table                         | Employees                      |
| Tuple       | A row or record                 | Ravi's complete record         |
| Attribute   | A column                        | employee_id                    |
| Domain      | Allowed values for an attribute | Age must be a positive integer |
| Degree      | Number of columns               | 4 in Employees                 |
| Cardinality | Number of rows                  | 4 in Employees                 |

Important distinction:

- Degree = Number of columns.
- Cardinality = Number of rows.

If you add another employee, cardinality increases. If you add a new column such as email, degree increases.

### **What are relationships?**

Relationships connect data stored in different tables.

For example, `department_id` connects Employees and Departments.

**Employees**

| employee_id | department_id |
| ----------- | ------------- |
| 101         | 10            |
| 102         | 20            |
| 103         | 10            |

department_id

**Departments**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |

There are three common relationship types.

### **One-to-one relationship (1:1)**

One record in Table A connects to one record in Table B.

Example:

- One person has one passport.
- One passport belongs to one person.

### **One-to-many relationship (1:N)**

One record in Table A connects to multiple records in Table B.

Example:

- One department has many employees.
- Each employee belongs to one department.

This is the relationship between our Employees and Departments tables.

### **Many-to-many relationship (M:N)**

Multiple records in Table A connect to multiple records in Table B.

Example:

- One employee works on multiple projects.
- One project has multiple employees.

We handle this using an intermediate table.

**Employees**

| employee_id | name  |
| ----------- | ----- |
| 101         | Ravi  |
| 102         | Priya |

**Projects**

| project_id | project_name |
| ---------- | ------------ |
| 501        | Website      |
| 502        | Mobile App   |

**Employee_Projects**

| employee_id | project_id |
| ----------- | ---------- |
| 101         | 501        |
| 101         | 502        |
| 102         | 501        |

The intermediate table connects employees and projects.

### **What are database constraints?**

Constraints are rules that protect the accuracy and validity of data.

Consider these important constraints:

| Constraint  | Purpose                               |
| ----------- | ------------------------------------- |
| NOT NULL    | Prevents missing values               |
| UNIQUE      | Prevents duplicate values             |
| PRIMARY KEY | Uniquely identifies each row          |
| FOREIGN KEY | Enforces relationships between tables |
| CHECK       | Validates a condition                 |
| DEFAULT     | Supplies a default value              |

Example:

```
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    age INT CHECK (age >= 18),
    email VARCHAR(150) UNIQUE,
    salary DECIMAL(10, 2) DEFAULT 30000,
    department_id INT
);
```

Explanation:

- `employee_id` uniquely identifies each employee.
- `name` must have a value.
- `age` must be at least 18.
- `email` must be unique.
- `salary` defaults to 30000 if no value is supplied.

We will study primary keys and foreign keys in more detail in the next lesson.

### **What is NULL?**

NULL represents a missing or unknown value.

Suppose an employee has not provided an email address.

| employee_id | name  | email             |
| ----------- | ----- | ----------------- |
| 101         | Ravi  | ravi\@example.com |
| 102         | Priya | NULL              |

NULL is different from:

- `0`, which is a numeric value.
- `''`, which is an empty string.
- `'NULL'`, which is ordinary text.

You cannot check NULL using ordinary equality.

Incorrect:

```
SELECT * FROM Employees
WHERE email = NULL;
```

Correct:

```
SELECT * FROM Employees
WHERE email IS NULL;
```

To find employees whose email is available:

```
SELECT * FROM Employees
WHERE email IS NOT NULL;
```

Remember this for interviews: NULL represents an unknown or missing value, so comparisons involving NULL generally produce UNKNOWN rather than TRUE or FALSE.

## **Solved interview questions**

**What is the difference between degree and cardinality?**

Answer:

- Degree is the number of columns.
- Cardinality is the number of rows.

A table with 5 columns and 100 rows has degree 5 and cardinality 100.

**What is the difference between a tuple and an attribute?**

Answer:

- Tuple means a row.
- Attribute means a column.

**Why do we need an intermediate table for a many-to-many relationship?**

Answer: Because one row in either table can be associated with multiple rows in the other. The intermediate table stores each association separately.

**Can a table have multiple NULL values in a column?**

Answer: Generally, yes, if the column allows NULL. However, behavior for UNIQUE constraints varies between database systems.

**Can a foreign key contain NULL?**

Answer: Yes, unless the column also has a NOT NULL constraint. NULL means the relationship is currently unspecified.

**What happens if you insert an employee with a department ID that does not exist?**

Answer: If a foreign key constraint enforces the relationship, the database rejects the insert.

## **Quick revision**

- Relation = Table.
- Tuple = Row.
- Attribute = Column.
- Degree = Number of columns.
- Cardinality = Number of rows.
- Domain = Allowed values.
- 1:1 = One-to-one.
- 1:N = One-to-many.
- M:N = Many-to-many.
- Constraints = Rules that protect data integrity.
- NULL = Missing or unknown value.

## **DBMS: Database Keys**

Database keys help identify records and establish relationships between tables.

They are among the most important DBMS interview topics. They also form the foundation for SQL joins and database design.

Let's use one employee table throughout this lesson.

### **Sample Employees table**

| employee_id | email            | phone      | name  | department_id |
| ----------- | ---------------- | ---------- | ----- | ------------- |
| 101         | ravi\@gmail.com  | 9876543210 | Ravi  | 10            |
| 102         | priya\@gmail.com | 9876543211 | Priya | 20            |
| 103         | arjun\@gmail.com | 9876543212 | Arjun | 10            |
| 104         | sneha\@gmail.com | 9876543213 | Sneha | 30            |

Assume:

- Every employee has a unique employee ID.
- Every employee has a unique email.
- Every employee has a unique phone number.

## **Super key**

A super key is any column or combination of columns that uniquely identifies a row.

In our table, these are super keys:

- `employee_id`
- `email`
- `phone`
- `employee_id + name`
- `email + phone`
- `employee_id + email + phone`

Why is `employee_id + name` a super key?

Because employee_id already identifies the employee uniquely. Adding name does not remove that uniqueness.

A super key can contain unnecessary columns.

## **Candidate key**

A candidate key is a minimal super key.

Minimal means you cannot remove any column from it without losing its uniqueness.

In our example:

- `employee_id`
- `email`
- `phone`

These are candidate keys.

But `employee_id + name` is not a candidate key because employee_id alone is enough.

**Remember: Every candidate key is a super key, but every super key is not a candidate key.**

## **Primary key**

A primary key is the candidate key selected to identify each row in a table.

Suppose we select `employee_id`.

```
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    email VARCHAR(100) UNIQUE,
    name VARCHAR(100)
);
```

Important properties:

- Must be unique.
- Cannot contain NULL.
- A table has only one primary key constraint.
- It can consist of multiple columns.

Why choose employee_id instead of email?

Employee IDs are often stable. Email addresses can change.

## **Alternate key**

An alternate key is a candidate key that was not selected as the primary key.

In our example:

- Primary key: `employee_id`
- Alternate keys: `email`, `phone`

Both could uniquely identify employees, but we selected employee_id.

## **Foreign key**

A foreign key is a column or combination of columns that references a candidate key, usually the primary key, in another table.

Consider these tables.

**Departments**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |
| 30            | Finance         |

**Employees**

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 101         | Ravi  | 10            |
| 102         | Priya | 20            |
| 103         | Arjun | 10            |
| 104         | Sneha | 30            |

Here:

- `Departments.department_id` is the primary key.
- `Employees.department_id` is the foreign key.

SQL implementation:

```
CREATE TABLE Departments (
    department_id INT PRIMARY KEY,
    department_name VARCHAR(100)
);

CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    department_id INT,
    FOREIGN KEY (department_id)
        REFERENCES Departments(department_id)
);
```

What does this foreign key achieve?

It prevents an employee from being assigned to a department that does not exist.

For example:

```
INSERT INTO Employees
VALUES (105, 'Kiran', 99);
```

This insert fails because department 99 does not exist.

### **Can a foreign key contain duplicate values?**

Yes.

Look at the Employees table:

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 101         | Ravi  | 10            |
| 102         | Priya | 20            |
| 103         | Arjun | 10            |

Department ID 10 appears twice.

This is valid because multiple employees can belong to the same department.

A foreign key does not need to be unique.

### **Can a foreign key contain NULL?**

Yes, unless you define it as NOT NULL.

For example, an employee might not yet have an assigned department.

```
department_id INT NULL
```

The foreign key constraint still applies to non-NULL values.

## **Composite key**

A composite key consists of two or more columns that together uniquely identify a row.

Consider an Employee_Projects table.

| employee_id | project_id | assigned_date |
| ----------- | ---------- | ------------- |
| 101         | 501        | 2026-01-10    |
| 101         | 502        | 2026-01-15    |
| 102         | 501        | 2026-01-12    |

Neither column alone is unique.

- employee_id 101 appears twice.
- project_id 501 appears twice.

But the combination is unique.

```
CREATE TABLE Employee_Projects (
    employee_id INT,
    project_id INT,
    assigned_date DATE,
    PRIMARY KEY (employee_id, project_id)
);
```

Here, `(employee_id, project_id)` is the composite primary key.

This also illustrates an important point: a composite key is not a separate alternative to a primary key. It describes a key made from multiple columns.

## **Natural key vs surrogate key**

These are also common interview terms.

**Natural key**

A key that has real-world meaning.

Examples:

- Email address
- Passport number
- Employee identification number issued by an organization

**Surrogate key**

An artificial identifier created specifically for database records.

Example:

```
employee_id INT AUTO_INCREMENT PRIMARY KEY
```

The database generates the employee ID automatically.

Comparison:

| Natural key                | Surrogate key                    |
| -------------------------- | -------------------------------- |
| Has business meaning       | Has no inherent business meaning |
| Comes from real-world data | Generated for database use       |
| Might change               | Usually remains stable           |
| Example: email             | Example: generated employee ID   |

A surrogate key is often preferred when natural identifiers might change or are large and complicated.

## **Complete key comparison**

| Key           | Main purpose                      |
| ------------- | --------------------------------- |
| Super key     | Uniquely identifies a row         |
| Candidate key | Minimal super key                 |
| Primary key   | Selected candidate key            |
| Alternate key | Candidate key not selected        |
| Foreign key   | References a key in another table |
| Composite key | Uses multiple columns             |
| Natural key   | Uses meaningful real-world data   |
| Surrogate key | Uses an artificial identifier     |

## **Solved Google interview questions**

**Can a table have multiple candidate keys?**

Answer: Yes. A table can have multiple candidate keys, but only one primary key constraint.

**Can a primary key contain NULL?**

Answer: No. A primary key must uniquely identify every row and cannot contain NULL.

**Can a foreign key contain duplicate values?**

Answer: Yes. Multiple employees can reference the same department.

**Can a foreign key reference a column other than the primary key?**

Answer: Yes. It can reference another candidate key, typically one enforced by a UNIQUE constraint. Exact requirements depend on the DBMS.

**What is the difference between a candidate key and a primary key?**

Answer: A candidate key is any minimal unique identifier. A primary key is the candidate key selected as the main identifier.

**Can a composite primary key contain three columns?**

Answer: Yes. A primary key can consist of two or more columns.

**Why use a surrogate key instead of an email address as a primary key?**

Answer: Email addresses can change. A generated identifier is generally more stable and easier to reference.

**Can a table have both a composite primary key and other unique constraints?**

Answer: Yes. A table can have one primary key constraint made from multiple columns and additional UNIQUE constraints on other columns.

## **One important concept: ON DELETE behavior**

Suppose a department has several employees. What happens if someone deletes the department?

A foreign key lets you define the behavior.

```
FOREIGN KEY (department_id)
REFERENCES Departments(department_id)
ON DELETE CASCADE
```

CASCADE means deleting the department also deletes employees referencing it.

Other common options:

- RESTRICT or NO ACTION: Prevent deletion while dependent records exist, subject to database-specific timing rules.
- SET NULL: Set the foreign key to NULL when the referenced row is deleted, if the column allows NULL.
- SET DEFAULT: Set the foreign key to its default value, where supported.

Be careful with CASCADE. Deleting one parent record might delete many child records.

## **Revision example**

Given this table:

| student_id | email        | course_id |
| ---------- | ------------ | --------- |
| 1          | a\@gmail.com | 10        |
| 2          | b\@gmail.com | 10        |
| 3          | c\@gmail.com | 20        |

Assume student_id and email are each unique, and course_id references a Courses table.

- Super keys: `student_id`, `email`, and combinations containing either.
- Candidate keys: `student_id`, `email`.
- If student_id is selected, it is the primary key.
- Email is an alternate key.
- Course_id is a foreign key.
- Course_id can contain duplicates.

## **DBMS: SQL Fundamentals**

Now we'll start SQL, one of the most important practical areas in DBMS interviews.

### **What is SQL?**

SQL stands for Structured Query Language.

It is a language used to communicate with relational databases.

You use SQL to:

- Create tables.
- Insert records.
- Retrieve data.
- Update records.
- Delete records.
- Control access.
- Manage transactions.

For example, suppose you want to retrieve all employees from a database.

```
SELECT * FROM Employees;
```

This is an SQL query.

### **What is a query?**

A query is a request sent to a database to perform an operation or retrieve information.

Examples:

```
SELECT * FROM Employees;
```

Retrieves employee records.

```
DELETE FROM Employees
WHERE employee_id = 101;
```

Deletes the employee whose ID is 101.

### **SQL command categories**

SQL commands are commonly divided into five categories.

**DDL**

Data Definition Language

Defines database structures.

Commands: CREATE, ALTER, DROP, TRUNCATE

**DML**

Data Manipulation Language

Changes the data stored in tables.

Commands: INSERT, UPDATE, DELETE

**DQL**

Data Query Language

Retrieves data.

Commands: SELECT

**DCL**

Data Control Language

Controls database permissions.

Commands: GRANT, REVOKE

**TCL**

Transaction Control Language

Controls transactions.

Commands: COMMIT, ROLLBACK, SAVEPOINT

Let's understand each category with examples.

## **DDL: Data Definition Language**

DDL commands define or modify database structures.

### **CREATE**

Creates a new database object, such as a table.

```
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    salary DECIMAL(10, 2)
);
```

Explanation:

- `CREATE TABLE Employees` creates a table named Employees.
- `employee_id INT` creates an integer column.
- `name VARCHAR(100)` stores text up to 100 characters.
- `salary DECIMAL(10, 2)` stores numbers with two digits after the decimal point.

### **ALTER**

Changes the structure of an existing table.

Add a column:

```
ALTER TABLE Employees
ADD email VARCHAR(150);
```

Change a column's data type:

```
ALTER TABLE Employees
ALTER COLUMN name TYPE VARCHAR(150);
```

The syntax for changing a column's type differs between database systems. The example above uses PostgreSQL syntax.

### **DROP**

Deletes a database object, including its structure.

```
DROP TABLE Employees;
```

The table itself is removed.

### **TRUNCATE**

Removes all records from a table while keeping the table structure.

```
TRUNCATE TABLE Employees;
```

After truncation:

- The table still exists.
- Its columns remain.
- Its records are removed.

## **DML: Data Manipulation Language**

DML commands modify the records inside tables.

### **INSERT**

Adds new records.

```
INSERT INTO Employees
(employee_id, name, age, salary)
VALUES
(101, 'Ravi', 25, 60000);
```

You can insert multiple records in one statement:

```
INSERT INTO Employees
(employee_id, name, age, salary)
VALUES
(102, 'Priya', 28, 45000),
(103, 'Arjun', 26, 55000),
(104, 'Sneha', 30, 65000);
```

### **UPDATE**

Modifies existing records.

```
UPDATE Employees
SET salary = 70000
WHERE employee_id = 101;
```

This changes Ravi's salary to 70000.

Important: Always understand the WHERE condition before executing an UPDATE.

Without WHERE:

```
UPDATE Employees
SET salary = 70000;
```

Every employee's salary becomes 70000.

### **DELETE**

Removes selected records.

```
DELETE FROM Employees
WHERE employee_id = 103;
```

This deletes Arjun's record.

Without WHERE:

```
DELETE FROM Employees;
```

All records are deleted, but the table structure remains.

## **DQL: Data Query Language**

### **SELECT**

Retrieves data from a table.

Retrieve all columns:

```
SELECT * FROM Employees;
```

Retrieve selected columns:

```
SELECT name, salary
FROM Employees;
```

Retrieve employees earning more than 50000:

```
SELECT *
FROM Employees
WHERE salary > 50000;
```

We'll study filtering, sorting, grouping and joins in detail in upcoming lessons.

## **DCL: Data Control Language**

DCL controls permissions.

### **GRANT**

Gives a user permission.

```
GRANT SELECT
ON Employees
TO analyst;
```

This grants the analyst permission to read employee records, subject to the DBMS's permission model.

### **REVOKE**

Removes a permission.

```
REVOKE SELECT
ON Employees
FROM analyst;
```

## **TCL: Transaction Control Language**

TCL manages transactions.

A transaction is a group of database operations treated as one logical unit.

Common commands:

- COMMIT: Saves transaction changes.
- ROLLBACK: Undoes uncommitted changes.
- SAVEPOINT: Creates a point to which you can roll back.

Example:

```
BEGIN;

UPDATE Employees
SET salary = 75000
WHERE employee_id = 101;

SAVEPOINT salary_updated;

UPDATE Employees
SET salary = 80000
WHERE employee_id = 102;

ROLLBACK TO SAVEPOINT salary_updated;

COMMIT;
```

What happens?

1. A transaction begins.
2. Ravi's salary changes to 75000.
3. A savepoint is created.
4. Priya's salary changes to 80000.
5. The second update is rolled back.
6. The transaction commits.

Final result:

- Ravi's salary change is saved.
- Priya's salary change is undone.

Exact transaction syntax and savepoint behavior vary by DBMS.

## **DELETE vs TRUNCATE vs DROP**

This is a common interview question.

| Feature                 | DELETE                  | TRUNCATE      | DROP             |
| ----------------------- | ----------------------- | ------------- | ---------------- |
| Removes records         | Yes                     | Yes, all      | Yes              |
| Removes table structure | No                      | No            | Yes              |
| Supports WHERE          | Yes                     | No            | No               |
| Removes selected rows   | Yes                     | No            | No               |
| Typical purpose         | Remove specific records | Empty a table | Remove the table |

A few important qualifications:

- DELETE is a DML command.
- TRUNCATE and DROP are DDL commands in common SQL classifications.
- Rollback behavior for TRUNCATE and DDL depends on the DBMS.
- TRUNCATE often resets identity counters, but this behavior varies.

### **Example to understand the difference**

Suppose Employees contains 100 records.

```
DELETE FROM Employees
WHERE employee_id = 101;
```

Result: One matching employee is removed.

```
TRUNCATE TABLE Employees;
```

Result: All 100 records are removed. The table remains.

```
DROP TABLE Employees;
```

Result: The entire table is removed.

## **SQL execution example**

Let's use the following table.

**Employees**

| employee_id | name  | age | salary |
| ----------- | ----- | --- | ------ |
| 101         | Ravi  | 25  | 60000  |
| 102         | Priya | 28  | 45000  |
| 103         | Arjun | 26  | 55000  |
| 104         | Sneha | 30  | 65000  |

Query:

```
SELECT name, salary
FROM Employees
WHERE salary > 50000;
```

Result:

| name  | salary |
| ----- | ------ |
| Ravi  | 60000  |
| Arjun | 55000  |
| Sneha | 65000  |

The database:

1. Reads the Employees table.
2. Checks which records satisfy `salary > 50000`.
3. Returns only the requested columns.

This is a simplified explanation. Actual query execution involves parsing, planning and execution, which we'll study later.

## **Solved interview questions**

**What is the difference between SQL and MySQL?**

SQL is a language. MySQL is a relational database management system that uses SQL.

**Which SQL command retrieves data?**

SELECT.

**Which command removes all rows but keeps the table?**

TRUNCATE.

**Which command removes the table itself?**

DROP.

**What happens when UPDATE is executed without WHERE?**

Every row in the table gets updated.

**What is the difference between DDL and DML?**

DDL changes database structures. DML changes the records stored inside those structures.

**What is COMMIT?**

COMMIT permanently saves the current transaction's changes according to the database's transaction rules.

**What is ROLLBACK?**

ROLLBACK undoes uncommitted changes in the current transaction.

## **Important revision**

| Command  | Category | Purpose                |
| -------- | -------- | ---------------------- |
| CREATE   | DDL      | Create a table         |
| ALTER    | DDL      | Modify table structure |
| DROP     | DDL      | Remove a table         |
| TRUNCATE | DDL      | Remove all rows        |
| INSERT   | DML      | Add records            |
| UPDATE   | DML      | Modify records         |
| DELETE   | DML      | Remove records         |
| SELECT   | DQL      | Retrieve records       |
| GRANT    | DCL      | Give permissions       |
| REVOKE   | DCL      | Remove permissions     |
| COMMIT   | TCL      | Save transaction       |
| ROLLBACK | TCL      | Undo transaction       |

## **DBMS: SQL Filtering and Sorting**

In the previous lesson, we learned how to create tables, insert records and retrieve data.

Now we'll learn how to retrieve specific records based on conditions.

We'll use this Employees table throughout the lesson.

### **Sample Employees table**

| employee_id | name  | department  | age | salary |
| ----------- | ----- | ----------- | --- | ------ |
| 101         | Ravi  | Engineering | 25  | 60000  |
| 102         | Priya | HR          | 28  | 45000  |
| 103         | Arjun | Engineering | 26  | 55000  |
| 104         | Sneha | Finance     | 30  | 65000  |
| 105         | Kiran | HR          | 24  | 40000  |
| 106         | Meera | Engineering | 29  | 75000  |

## **WHERE clause**

WHERE filters records based on a condition.

Example: Find employees earning more than 55000.

```
SELECT *
FROM Employees
WHERE salary > 55000;
```

Result:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 60000  |
| 104         | Sneha | Finance     | 65000  |
| 106         | Meera | Engineering | 75000  |

The database checks each row and returns only rows satisfying the condition.

### **Comparison operators**

SQL supports these common comparison operators.

| Operator | Meaning  |
| -------- | -------- |
| =        | Equal to |

\|&#x20;

or != | Not equal to |

| >  | Greater than             |
| -- | ------------------------ |
| >= | Greater than or equal to |

\|  'HR';

````

Find employees earning at least 60000:

```sql
SELECT *
FROM Employees
WHERE salary >= 60000;
````

## **Logical operators**

Logical operators combine multiple conditions.

### **AND**

Both conditions must be TRUE.

Find Engineering employees earning more than 55000.

```
SELECT *
FROM Employees
WHERE department = 'Engineering'
AND salary > 55000;
```

Result:

| name  | department  | salary |
| ----- | ----------- | ------ |
| Ravi  | Engineering | 60000  |
| Meera | Engineering | 75000  |

### **OR**

At least one condition must be TRUE.

Find employees from HR or Finance.

```
SELECT *
FROM Employees
WHERE department = 'HR'
OR department = 'Finance';
```

Result:

| name  | department |
| ----- | ---------- |
| Priya | HR         |
| Sneha | Finance    |
| Kiran | HR         |

### **NOT**

Reverses a condition.

Find employees who are not from Engineering.

```
SELECT *
FROM Employees
WHERE NOT department = 'Engineering';
```

This is equivalent to:

```
SELECT *
FROM Employees
WHERE department <> 'Engineering';
```

### **Combining AND and OR**

Suppose you want:

- Employees from Engineering earning more than 55000.
- Or employees from HR earning more than 40000.

```
SELECT *
FROM Employees
WHERE (department = 'Engineering' AND salary > 55000)
OR (department = 'HR' AND salary > 40000);
```

Use parentheses to make the intended logic clear.

Without parentheses, AND has higher precedence than OR in SQL.

## **IN operator**

IN checks whether a value matches any value in a specified list.

Instead of writing:

```
SELECT *
FROM Employees
WHERE department = 'HR'
OR department = 'Finance'
OR department = 'Engineering';
```

You can write:

```
SELECT *
FROM Employees
WHERE department IN ('HR', 'Finance', 'Engineering');
```

This is shorter and easier to maintain.

### **NOT IN**

Find employees who are not in HR or Finance.

```
SELECT *
FROM Employees
WHERE department NOT IN ('HR', 'Finance');
```

Result:

| name  | department  |
| ----- | ----------- |
| Ravi  | Engineering |
| Arjun | Engineering |
| Meera | Engineering |

Important: NULL values in a NOT IN list can cause the condition to evaluate to UNKNOWN for all rows. Be careful when the list comes from a subquery that might return NULL.

## **BETWEEN operator**

BETWEEN checks whether a value falls within an inclusive range.

Find employees earning between 50000 and 65000.

```
SELECT *
FROM Employees
WHERE salary BETWEEN 50000 AND 65000;
```

Result:

| name  | salary |
| ----- | ------ |
| Ravi  | 60000  |
| Arjun | 55000  |
| Sneha | 65000  |

Notice that both 50000 and 65000 are included.

BETWEEN is equivalent to:

```
WHERE salary >= 50000
AND salary <= 65000;
```

NOT BETWEEN:

```
SELECT *
FROM Employees
WHERE salary NOT BETWEEN 50000 AND 65000;
```

## **LIKE operator**

LIKE searches for patterns in text.

It uses two important wildcards:

| Wildcard | Meaning                 |
| -------- | ----------------------- |
| `%`      | Zero or more characters |
| `_`      | Exactly one character   |

### **Find names starting with R**

```
SELECT *
FROM Employees
WHERE name LIKE 'R%';
```

Result: Ravi.

### **Find names ending with a**

```
SELECT *
FROM Employees
WHERE name LIKE '%a';
```

Result: Priya and Meera.

### **Find names containing ee**

```
SELECT *
FROM Employees
WHERE name LIKE '%ee%';
```

Result: Meera.

### **Find names with exactly four characters**

```
SELECT *
FROM Employees
WHERE name LIKE '____';
```

Each underscore represents one character.

Result: Ravi.

Note: Case sensitivity depends on the database system and its collation settings.

## **NULL filtering**

NULL represents missing or unknown information.

Suppose the table contains:

| employee_id | name  | email            |
| ----------- | ----- | ---------------- |
| 101         | Ravi  | ravi\@gmail.com  |
| 102         | Priya | NULL             |
| 103         | Arjun | arjun\@gmail.com |

To find employees without email addresses:

```
SELECT *
FROM Employees
WHERE email IS NULL;
```

To find employees with email addresses:

```
SELECT *
FROM Employees
WHERE email IS NOT NULL;
```

Never use `= NULL` or `<> NULL`.

Why?

SQL uses three-valued logic:

- TRUE
- FALSE
- UNKNOWN

A comparison involving NULL usually produces UNKNOWN.

WHERE returns rows only when the condition is TRUE.

## **ORDER BY clause**

ORDER BY sorts query results.

### **Ascending order**

Find employees ordered by salary from lowest to highest.

```
SELECT *
FROM Employees
ORDER BY salary ASC;
```

ASC means ascending. It is the default.

### **Descending order**

Find employees ordered by salary from highest to lowest.

```
SELECT *
FROM Employees
ORDER BY salary DESC;
```

Result:

| name  | salary |
| ----- | ------ |
| Meera | 75000  |
| Sneha | 65000  |
| Ravi  | 60000  |
| Arjun | 55000  |
| Priya | 45000  |
| Kiran | 40000  |

### **Sorting by multiple columns**

Suppose you want to sort employees:

- First by department alphabetically.
- Then by salary from highest to lowest within each department.

```
SELECT *
FROM Employees
ORDER BY department ASC, salary DESC;
```

The database sorts using the first column. When department values are equal, it uses salary to determine the order.

## **LIMIT clause**

LIMIT restricts how many rows a query returns.

Find the top three highest-paid employees.

```
SELECT *
FROM Employees
ORDER BY salary DESC
LIMIT 3;
```

Result:

| name  | salary |
| ----- | ------ |
| Meera | 75000  |
| Sneha | 65000  |
| Ravi  | 60000  |

Important: LIMIT without ORDER BY does not guarantee which records you receive.

### **OFFSET**

OFFSET skips a specified number of rows.

Example:

```
SELECT *
FROM Employees
ORDER BY salary DESC
LIMIT 2 OFFSET 2;
```

How does this work?

1. Sort employees by salary descending.
2. Skip the first two records.
3. Return the next two records.

Result:

| name  | salary |
| ----- | ------ |
| Ravi  | 60000  |
| Arjun | 55000  |

This is commonly used for pagination.

Syntax varies across databases. For example, SQL Server uses `OFFSET ... FETCH`, while Oracle supports `OFFSET ... FETCH`.

## **SQL execution order**

This is an important interview concept.

Consider:

```
SELECT name, salary
FROM Employees
WHERE salary > 50000
ORDER BY salary DESC
LIMIT 3;
```

The logical processing order is:

**1**

**FROM**

Identify the source table.

**2**

**WHERE**

Filter records.

**3**

**SELECT**

Choose the requested columns.

**4**

**ORDER BY**

Sort the result.

**5**

**LIMIT**

Restrict the number of rows.

This is the logical order, not necessarily the physical order in which the database engine executes operations.

Why is this important?

Because WHERE executes before SELECT in logical processing. Therefore, you generally cannot use a SELECT alias directly in WHERE.

Example:

```
SELECT salary * 12 AS annual_salary
FROM Employees
WHERE annual_salary > 600000;
```

This generally fails because `annual_salary` is defined in SELECT, which logically occurs after WHERE.

Instead:

```
SELECT salary * 12 AS annual_salary
FROM Employees
WHERE salary * 12 > 600000;
```

## **Solved interview questions**

**What is the difference between WHERE and ORDER BY?**

WHERE filters records. ORDER BY sorts the returned records.

**What is the difference between AND and OR?**

AND requires all conditions to be TRUE. OR requires at least one condition to be TRUE.

**Is BETWEEN inclusive?**

Yes. Both boundary values are included.

**What is the difference between % and \_ in LIKE?**

% matches zero or more characters. \_ matches exactly one character.

**How do you find records with NULL values?**

Use IS NULL.

**How do you find the second-highest salary?**

One approach:

```
SELECT DISTINCT salary
FROM Employees
ORDER BY salary DESC
LIMIT 1 OFFSET 1;
```

This returns the second-highest distinct salary.

**Why should you use ORDER BY with LIMIT?**

Without ORDER BY, the database does not guarantee which records it returns.

**What is the logical SQL execution order?**

FROM, WHERE, GROUP BY, HAVING, SELECT, ORDER BY, LIMIT.

## **Practice queries with answers**

Use the Employees table from this lesson.

**Find all employees earning less than 50000.**

```
SELECT *
FROM Employees
WHERE salary < 50000;
```

Answer: Priya and Kiran.

**Find Engineering employees aged between 25 and 29.**

```
SELECT *
FROM Employees
WHERE department = 'Engineering'
AND age BETWEEN 25 AND 29;
```

Answer: Ravi, Arjun and Meera.

**Find employees whose names start with A or S.**

```
SELECT *
FROM Employees
WHERE name LIKE 'A%'
OR name LIKE 'S%';
```

Answer: Arjun and Sneha.

**Find the three lowest-paid employees.**

```
SELECT *
FROM Employees
ORDER BY salary ASC
LIMIT 3;
```

Answer: Kiran, Priya and Arjun.

**Find employees who are not from HR and earn at least 60000.**

```
SELECT *
FROM Employees
WHERE department <> 'HR'
AND salary >= 60000;
```

Answer: Ravi, Sneha and Meera.

## **DBMS: Aggregate Functions and Grouping**

So far, we have retrieved individual employee records using SELECT and WHERE.

Now suppose your manager asks:

- What is the total salary paid to all employees?
- What is the average salary?
- How many employees work in Engineering?
- Which department has the highest average salary?

Retrieving individual records is not enough. We need aggregate functions.

## **Aggregate functions**

Aggregate functions perform calculations on multiple rows and return a single result.

We'll use this Employees table.

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 60000  |
| 102         | Priya | HR          | 45000  |
| 103         | Arjun | Engineering | 55000  |
| 104         | Sneha | Finance     | 65000  |
| 105         | Kiran | HR          | 40000  |
| 106         | Meera | Engineering | 75000  |

SQL provides five commonly used aggregate functions.

### **COUNT()**

Counts records or non-NULL values.

Count all employees:

```
SELECT COUNT(*)
FROM Employees;
```

Output:

```
6
```

Count employees with a salary value:

```
SELECT COUNT(salary)
FROM Employees;
```

Output:

```
6
```

What's the difference?

- COUNT(\*) counts all rows.
- COUNT(column) counts only non-NULL values in that column.

Suppose one employee's salary is NULL. COUNT(\*) still counts that employee, but COUNT(salary) does not.

Count distinct departments:

```
SELECT COUNT(DISTINCT department)
FROM Employees;
```

Output:

```
3
```

### **SUM()**

Calculates the total of numeric values.

```
SELECT SUM(salary)
FROM Employees;
```

Calculation:

60,000 + 45,000 + 55,000 + 65,000 + 40,000 + 75,000

Output:

```
340000
```

### **AVG()**

Calculates the average of non-NULL numeric values.

```
SELECT AVG(salary)
FROM Employees;
```

Calculation:

\\[ \frac{340000}{6}=56666.67 \\]

Output:

```
56666.67
```

### **MIN()**

Returns the smallest value.

```
SELECT MIN(salary)
FROM Employees;
```

Output:

```
40000
```

### **MAX()**

Returns the largest value.

```
SELECT MAX(salary)
FROM Employees;
```

Output:

```
75000
```

### **All five functions together**

```
SELECT
    COUNT(*) AS total_employees,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary,
    MIN(salary) AS minimum_salary,
    MAX(salary) AS maximum_salary
FROM Employees;
```

Output:

| total_employees | total_salary | average_salary | minimum_salary | maximum_salary |
| --------------- | ------------ | -------------- | -------------- | -------------- |
| 6               | 340000       | 56666.67       | 40000          | 75000          |

Notice that we used aliases with AS.

An alias gives a temporary name to a column or expression in the query result.

## **GROUP BY**

Aggregate functions calculate results across rows.

But what if you want separate calculations for each department?

For example:

- Engineering total salary.
- HR total salary.
- Finance total salary.

This is where GROUP BY comes in.

GROUP BY groups rows that share the same value.

```
SELECT department, SUM(salary)
FROM Employees
GROUP BY department;
```

Output:

| department  | sum    |
| ----------- | ------ |
| Engineering | 190000 |
| HR          | 85000  |
| Finance     | 65000  |

Let's understand the calculation.

Engineering:

60,000 + 55,000 + 75,000 = 190,000

HR:

45,000 + 40,000 = 85,000

Finance:

65,000 = 65,000

The database groups employees by department and calculates the sum for each group.

### **Multiple aggregate functions with GROUP BY**

```
SELECT
    department,
    COUNT(*) AS employee_count,
    SUM(salary) AS total_salary,
    AVG(salary) AS average_salary
FROM Employees
GROUP BY department;
```

Output:

| department  | employee_count | total_salary | average_salary |
| ----------- | -------------- | ------------ | -------------- |
| Engineering | 3              | 190000       | 63333.33       |
| HR          | 2              | 85000        | 42500          |
| Finance     | 1              | 65000        | 65000          |

This is a common real-world reporting query.

### **GROUP BY multiple columns**

You can group using more than one column.

Suppose you have:

| employee_id | department  | city      | salary |
| ----------- | ----------- | --------- | ------ |
| 101         | Engineering | Hyderabad | 60000  |
| 102         | HR          | Hyderabad | 45000  |
| 103         | Engineering | Mumbai    | 55000  |
| 104         | Finance     | Hyderabad | 65000  |
| 105         | HR          | Mumbai    | 40000  |
| 106         | Engineering | Hyderabad | 75000  |

Query:

```
SELECT
    department,
    city,
    COUNT(*) AS employee_count
FROM Employees
GROUP BY department, city;
```

Output:

| department  | city      | employee_count |
| ----------- | --------- | -------------- |
| Engineering | Hyderabad | 2              |
| Engineering | Mumbai    | 1              |
| HR          | Hyderabad | 1              |
| HR          | Mumbai    | 1              |
| Finance     | Hyderabad | 1              |

The database creates a separate group for each department-city combination.

## **HAVING clause**

Now suppose your manager asks:

"Show only departments whose average salary is greater than 50000."

We already know how to calculate average salary using GROUP BY.

But we need to filter the groups.

That's the purpose of HAVING.

```
SELECT
    department,
    AVG(salary) AS average_salary
FROM Employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

Output:

| department  | average_salary |
| ----------- | -------------- |
| Engineering | 63333.33       |
| Finance     | 65000          |

HR is excluded because its average salary is 42500.

### **WHERE vs HAVING**

This is one of the most frequently asked DBMS interview questions.

| WHERE                                                    | HAVING                                  |
| -------------------------------------------------------- | --------------------------------------- |
| Filters individual rows                                  | Filters groups                          |
| Applied before grouping                                  | Applied after grouping                  |
| Normally used for row conditions                         | Commonly used with aggregate conditions |
| Cannot use aggregate functions directly in its condition | Supports aggregate conditions           |

Example using WHERE:

```
SELECT *
FROM Employees
WHERE salary > 50000;
```

This filters individual employees.

Example using HAVING:

```
SELECT department, AVG(salary)
FROM Employees
GROUP BY department
HAVING AVG(salary) > 50000;
```

This filters departments after calculating their average salary.

### **Can we use WHERE and HAVING together?**

Yes.

Suppose you want departments with an average salary greater than 50000, but only consider employees earning at least 50000.

```
SELECT
    department,
    AVG(salary) AS average_salary
FROM Employees
WHERE salary >= 50000
GROUP BY department
HAVING AVG(salary) > 50000;
```

Execution:

- WHERE removes employees earning below 50000.
- GROUP BY groups the remaining employees.
- AVG calculates each department's average.
- HAVING removes groups whose average is not greater than 50000.

This distinction is important.

## **Logical SQL execution order**

Let's extend the SQL execution order we learned earlier.

```
SELECT department, AVG(salary) AS avg_salary
FROM Employees
WHERE salary >= 40000
GROUP BY department
HAVING AVG(salary) > 50000
ORDER BY avg_salary DESC
LIMIT 2;
```

The logical processing order is:

**1**

**FROM**

Choose the source table.

**2**

**WHERE**

Filter individual rows.

**3**

**GROUP BY**

Create groups.

**4**

**HAVING**

Filter groups.

**5**

**SELECT**

Calculate and select output columns.

**6**

**ORDER BY**

Sort the results.

**7**

**LIMIT**

Restrict the output rows.

This is the logical order. The database optimizer decides the physical execution plan.

## **Important SQL interview problems**

### **Find the total number of employees in each department**

```
SELECT department, COUNT(*) AS total_employees
FROM Employees
GROUP BY department;
```

Output:

| department  | total_employees |
| ----------- | --------------- |
| Engineering | 3               |
| HR          | 2               |
| Finance     | 1               |

### **Find the highest salary in each department**

```
SELECT department, MAX(salary) AS highest_salary
FROM Employees
GROUP BY department;
```

Output:

| department  | highest_salary |
| ----------- | -------------- |
| Engineering | 75000          |
| HR          | 45000          |
| Finance     | 65000          |

### **Find departments having at least two employees**

```
SELECT department, COUNT(*) AS employee_count
FROM Employees
GROUP BY department
HAVING COUNT(*) >= 2;
```

Output:

| department  | employee_count |
| ----------- | -------------- |
| Engineering | 3              |
| HR          | 2              |

### **Find the department with the highest total salary**

```
SELECT department, SUM(salary) AS total_salary
FROM Employees
GROUP BY department
ORDER BY total_salary DESC
LIMIT 1;
```

Output:

| department  | total_salary |
| ----------- | ------------ |
| Engineering | 190000       |

## **Solved interview questions**

**What is an aggregate function?**

A function that calculates a result from multiple rows, such as COUNT, SUM or AVG.

**What is the difference between COUNT(\*) and COUNT(column)?**

COUNT(\*) counts all rows. COUNT(column) excludes rows where that column is NULL.

**Does AVG include NULL values?**

No. AVG ignores NULL values.

**Can GROUP BY work without aggregate functions?**

Yes. It can group rows based on column values, often to return distinct combinations.

**Can WHERE filter aggregate results?**

No. Use HAVING to filter groups based on aggregate calculations.

**Can HAVING be used without GROUP BY?**

Yes. A query without GROUP BY is treated as one group for aggregate evaluation. HAVING can filter that group.

**Can you select a column that is not included in GROUP BY or an aggregate function?**

In standard SQL, generally no. Some database systems allow exceptions under specific functional-dependency rules.

**What happens if you use GROUP BY department?**

Rows with the same department value are placed into the same group. NULL department values, if present, form a group too.

## **Key revision**

| Concept  | Purpose                       |
| -------- | ----------------------------- |
| COUNT()  | Count rows or non-NULL values |
| SUM()    | Calculate total               |
| AVG()    | Calculate average             |
| MIN()    | Find minimum                  |
| MAX()    | Find maximum                  |
| GROUP BY | Group matching records        |
| HAVING   | Filter grouped results        |
| WHERE    | Filter individual records     |

## **DBMS: SQL Joins**

Joins are one of the most important SQL interview topics.

In real applications, data is usually stored across multiple related tables. Joins help you combine that data and retrieve meaningful results.

Let's understand each join with practical examples.

## **Sample database**

We'll use two tables.

**Employees**

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 101         | Ravi  | 10            |
| 102         | Priya | 20            |
| 103         | Arjun | 10            |
| 104         | Sneha | 30            |
| 105         | Kiran | NULL          |

**Departments**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |
| 40            | Marketing       |

Notice:

- Ravi and Arjun belong to Engineering.
- Priya belongs to HR.
- Sneha belongs to department 30, which doesn't exist in Departments.
- Kiran has no department assigned.
- Marketing has no employees.

These unmatched records will help us understand joins.

## **What is a JOIN?**

A JOIN combines rows from two or more tables based on a related column.

Here, the matching column is `department_id`.

Basic syntax:

```
SELECT columns
FROM TableA
JOIN TableB
ON TableA.column = TableB.column;
```

Now let's study each type.

## **INNER JOIN**

INNER JOIN returns only rows with matching values in both tables.

```
SELECT
    Employees.name,
    Departments.department_name
FROM Employees
INNER JOIN Departments
ON Employees.department_id = Departments.department_id;
```

Output:

| name  | department_name |
| ----- | --------------- |
| Ravi  | Engineering     |
| Priya | HR              |
| Arjun | Engineering     |

Why are Sneha and Kiran missing?

- Sneha has department_id 30, which doesn't exist in Departments.
- Kiran has NULL as department_id, so it doesn't match.
- Marketing has no matching employee.

Only matching records appear.

Important: JOIN and INNER JOIN mean the same thing in common SQL syntax.

## **LEFT JOIN**

LEFT JOIN returns:

- All rows from the left table.
- Matching rows from the right table.
- NULL values for right-table columns when no match exists.

```
SELECT
    Employees.name,
    Departments.department_name
FROM Employees
LEFT JOIN Departments
ON Employees.department_id = Departments.department_id;
```

Output:

| name  | department_name |
| ----- | --------------- |
| Ravi  | Engineering     |
| Priya | HR              |
| Arjun | Engineering     |
| Sneha | NULL            |
| Kiran | NULL            |

Notice that every employee appears.

Sneha and Kiran remain in the output even though they have no matching department.

## **RIGHT JOIN**

RIGHT JOIN returns:

- All rows from the right table.
- Matching rows from the left table.
- NULL values for left-table columns when no match exists.

```
SELECT
    Employees.name,
    Departments.department_name
FROM Employees
RIGHT JOIN Departments
ON Employees.department_id = Departments.department_id;
```

Output:

| name  | department_name |
| ----- | --------------- |
| Ravi  | Engineering     |
| Arjun | Engineering     |
| Priya | HR              |
| NULL  | Marketing       |

Marketing appears because RIGHT JOIN preserves every row from the right table.

Sneha and Kiran don't appear because their records have no matching department.

## **FULL OUTER JOIN**

FULL OUTER JOIN returns:

- All matching rows.
- All unmatched rows from the left table.
- All unmatched rows from the right table.

```
SELECT
    Employees.name,
    Departments.department_name
FROM Employees
FULL OUTER JOIN Departments
ON Employees.department_id = Departments.department_id;
```

Output:

| name  | department_name |
| ----- | --------------- |
| Ravi  | Engineering     |
| Priya | HR              |
| Arjun | Engineering     |
| Sneha | NULL            |
| Kiran | NULL            |
| NULL  | Marketing       |

This includes every employee and every department.

Note: MySQL does not directly support FULL OUTER JOIN. You can achieve similar results using a UNION of LEFT JOIN and RIGHT JOIN queries.

## **CROSS JOIN**

CROSS JOIN returns every possible combination of rows from both tables.

Suppose we have:

**Colors**

| color |
| ----- |
| Red   |
| Blue  |

**Sizes**

| size   |
| ------ |
| Small  |
| Large  |
| Medium |

Query:

```
SELECT Colors.color, Sizes.size
FROM Colors
CROSS JOIN Sizes;
```

Output:

| color | size   |
| ----- | ------ |
| Red   | Small  |
| Red   | Large  |
| Red   | Medium |
| Blue  | Small  |
| Blue  | Large  |
| Blue  | Medium |

There are:

2 * 3 = 6 

rows.

If the first table has M rows and the second has N rows, a CROSS JOIN produces M × N combinations.

## **SELF JOIN**

A SELF JOIN joins a table with itself.

Consider an Employees table with a manager relationship.

| employee_id | name  | manager_id |
| ----------- | ----- | ---------- |
| 101         | Ravi  | NULL       |
| 102         | Priya | 101        |
| 103         | Arjun | 101        |
| 104         | Sneha | 102        |

Here:

- Ravi is the manager of Priya and Arjun.
- Priya is the manager of Sneha.

We want to display each employee alongside their manager.

```
SELECT
    E.name AS employee,
    M.name AS manager
FROM Employees E
LEFT JOIN Employees M
ON E.manager_id = M.employee_id;
```

Output:

| employee | manager |
| -------- | ------- |
| Ravi     | NULL    |
| Priya    | Ravi    |
| Arjun    | Ravi    |
| Sneha    | Priya   |

Why do we use E and M?

Both references point to the same Employees table, but they represent different roles.

- E represents the employee.
- M represents the manager.

These are table aliases.

## **Compare all JOIN types**

| JOIN            | What it returns                       |
| --------------- | ------------------------------------- |
| INNER JOIN      | Only matching rows                    |
| LEFT JOIN       | All left rows and matching right rows |
| RIGHT JOIN      | All right rows and matching left rows |
| FULL OUTER JOIN | All rows from both tables             |
| CROSS JOIN      | Every possible combination            |
| SELF JOIN       | A table joined with itself            |

## **Important interview concept: ON vs WHERE**

This is a common source of mistakes.

Consider:

```
SELECT E.name, D.department_name
FROM Employees E
LEFT JOIN Departments D
ON E.department_id = D.department_id
WHERE D.department_name = 'Engineering';
```

Output:

| name  | department_name |
| ----- | --------------- |
| Ravi  | Engineering     |
| Arjun | Engineering     |

Why are Sneha and Kiran missing?

Because the WHERE condition removes rows where `department_name` is NULL.

This makes the result behave like an INNER JOIN for this condition.

Now compare:

```
SELECT E.name, D.department_name
FROM Employees E
LEFT JOIN Departments D
ON E.department_id = D.department_id
AND D.department_name = 'Engineering';
```

Output:

| name  | department_name |
| ----- | --------------- |
| Ravi  | Engineering     |
| Priya | NULL            |
| Arjun | Engineering     |
| Sneha | NULL            |
| Kiran | NULL            |

Here, all employees remain.

The condition in ON controls which department rows match. It does not remove unmatched employee rows.

Remember:

- ON defines the matching condition.
- WHERE filters the resulting rows.

## **Find employees without a matching department**

This is a frequently asked SQL interview problem.

```
SELECT E.*
FROM Employees E
LEFT JOIN Departments D
ON E.department_id = D.department_id
WHERE D.department_id IS NULL;
```

Output:

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 104         | Sneha | 30            |
| 105         | Kiran | NULL          |

Why does this work?

1. LEFT JOIN keeps all employees.
2. Unmatched departments produce NULL values.
3. WHERE selects rows with no matching department.

Similarly, find departments without employees:

```
SELECT D.*
FROM Departments D
LEFT JOIN Employees E
ON D.department_id = E.department_id
WHERE E.employee_id IS NULL;
```

Output:

| department_id | department_name |
| ------------- | --------------- |
| 40            | Marketing       |

## **Solved Google interview questions**

**What is the difference between INNER JOIN and LEFT JOIN?**

INNER JOIN returns only matching rows. LEFT JOIN preserves all rows from the left table, even when no match exists.

**Can we join more than two tables?**

Yes. You can join multiple tables in a single query.

Example:

```
SELECT E.name, D.department_name, P.project_name
FROM Employees E
JOIN Departments D
    ON E.department_id = D.department_id
JOIN Employee_Projects EP
    ON E.employee_id = EP.employee_id
JOIN Projects P
    ON EP.project_id = P.project_id;
```

**What happens when a JOIN condition matches multiple rows?**

The result contains a row for each matching combination.

For example, if one department has 10 employees, joining that department to its employees produces 10 rows.

**Does a JOIN automatically remove duplicate rows?**

No. JOIN does not automatically remove duplicate rows. Use DISTINCT when you need unique output rows.

**Can we join tables without a foreign key?**

Yes. SQL JOIN only needs a matching condition. A declared foreign key is not mandatory.

**What is the difference between SELF JOIN and INNER JOIN?**

SELF JOIN describes joining a table to itself. INNER JOIN describes the matching behavior. A SELF JOIN can use INNER JOIN or LEFT JOIN.

**Does FULL OUTER JOIN include matching rows only once?**

Yes. Each matching pair appears once in the full outer join result, alongside unmatched rows from both sides.

## **Practical SQL problems with answers**

**Find the names of all employees and their department names, including employees without a department.**

```
SELECT E.name, D.department_name
FROM Employees E
LEFT JOIN Departments D
ON E.department_id = D.department_id;
```

**Find only employees who have a valid department.**

```
SELECT E.name, D.department_name
FROM Employees E
INNER JOIN Departments D
ON E.department_id = D.department_id;
```

**Find departments that have no employees.**

```
SELECT D.department_name
FROM Departments D
LEFT JOIN Employees E
ON D.department_id = E.department_id
WHERE E.employee_id IS NULL;
```

**Display each employee's name and manager's name.**

```
SELECT E.name AS employee, M.name AS manager
FROM Employees E
LEFT JOIN Employees M
ON E.manager_id = M.employee_id;
```

**Find all employees who belong to Engineering.**

```
SELECT E.name
FROM Employees E
JOIN Departments D
ON E.department_id = D.department_id
WHERE D.department_name = 'Engineering';
```

## **What you should remember**

- INNER JOIN returns matches.
- LEFT JOIN preserves the left table.
- RIGHT JOIN preserves the right table.
- FULL OUTER JOIN preserves both tables.
- CROSS JOIN creates combinations.
- SELF JOIN joins a table with itself.
- ON defines matching conditions.
- WHERE filters the result.
- LEFT JOIN plus IS NULL helps find unmatched records.

## **DBMS: Subqueries and Nested SQL Queries**

In the previous lesson, we learned how to combine tables using JOINs.

Now let's learn another important SQL concept: Subqueries.

### **What is a subquery?**

A subquery is a SQL query written inside another SQL query.

The inner query executes to provide information used by the outer query.

Consider this Employees table:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 60000  |
| 102         | Priya | HR          | 45000  |
| 103         | Arjun | Engineering | 55000  |
| 104         | Sneha | Finance     | 65000  |
| 105         | Kiran | HR          | 40000  |
| 106         | Meera | Engineering | 75000  |

Suppose you want to find employees earning more than the company's average salary.

First, calculate the average:

```
SELECT AVG(salary)
FROM Employees;
```

Output:

```
56666.67
```

Now find employees earning more than that amount:

```
SELECT *
FROM Employees
WHERE salary > 56666.67;
```

Output:

| name  | salary |
| ----- | ------ |
| Ravi  | 60000  |
| Sneha | 65000  |
| Meera | 75000  |

We can combine both queries using a subquery.

```
SELECT *
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
);
```

The inner query calculates the average salary. The outer query uses that result to filter employees.

This is the basic idea behind subqueries.

## **Types of subqueries**

We'll study four important types.

- Scalar subquery
- Multi-row subquery
- Multi-column subquery
- Correlated subquery

### **Scalar subquery**

A scalar subquery returns exactly one value, meaning one row and one column.

Example: Find employees earning more than the average salary.

```
SELECT name, salary
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
);
```

The inner query returns one value, 56666.67.

The outer query compares each employee's salary against it.

Other examples of scalar subqueries:

```
SELECT
    name,
    salary,
    (SELECT AVG(salary) FROM Employees) AS average_salary
FROM Employees;
```

This displays the company-wide average alongside every employee.

### **Multi-row subquery**

A multi-row subquery returns multiple rows.

Suppose we want to find employees who belong to departments where at least one employee earns more than 60000.

First, identify those departments:

```
SELECT department
FROM Employees
WHERE salary > 60000;
```

Output:

| department  |
| ----------- |
| Finance     |
| Engineering |

Now find employees in those departments:

```
SELECT *
FROM Employees
WHERE department IN (
    SELECT department
    FROM Employees
    WHERE salary > 60000
);
```

Output:

| name  | department  | salary |
| ----- | ----------- | ------ |
| Ravi  | Engineering | 60000  |
| Arjun | Engineering | 55000  |
| Sneha | Finance     | 65000  |
| Meera | Engineering | 75000  |

Why use IN?

Because the inner query returns multiple department values. IN checks whether the outer row's department matches any value in that result.

### **Multi-column subquery**

A multi-column subquery returns more than one column.

Example:

```
SELECT employee_id, name, department, salary
FROM Employees
WHERE (department, salary) IN (
    SELECT department, MAX(salary)
    FROM Employees
    GROUP BY department
);
```

Output:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 103         | Arjun | Engineering | 55000  |
| 104         | Sneha | Finance     | 65000  |
| 105         | Kiran | HR          | 40000  |
| 106         | Meera | Engineering | 75000  |

This example contains a problem: the inner query returns the maximum salary for each department, and the outer query returns employees matching any department-salary pair.

For Engineering, only Meera's salary is the maximum, 75000. Arjun should not appear.

The correct output is:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 104         | Sneha | Finance     | 65000  |
| 105         | Kiran | HR          | 40000  |
| 106         | Meera | Engineering | 75000  |

This is a useful pattern for finding the highest-paid employee in each department. It also handles ties by returning every employee tied for the department maximum.

Note: Row-value comparisons such as `(department, salary) IN (...)` are supported by PostgreSQL and several other databases. Syntax support varies.

## **Correlated subquery**

This is especially important for interviews.

A correlated subquery depends on the outer query.

Unlike an ordinary subquery, it references a column from the outer query.

Suppose you want to find employees earning more than the average salary of their own department.

First, understand the expected calculations:

| Department  | Average salary |
| ----------- | -------------- |
| Engineering | 63333.33       |
| HR          | 42500          |
| Finance     | 65000          |

Now consider this query:

```
SELECT E.name, E.department, E.salary
FROM Employees E
WHERE E.salary > (
    SELECT AVG(E2.salary)
    FROM Employees E2
    WHERE E2.department = E.department
);
```

Output:

| name  | department  | salary |
| ----- | ----------- | ------ |
| Ravi  | Engineering | 60000? |
| Meera | Engineering | 75000  |
| Priya | HR          | 45000  |

Let's correct that output by checking the conditions.

- Ravi earns 60000, below Engineering's average of 63333.33.
- Arjun earns 55000, below the average.
- Meera earns 75000, above the average.
- Priya earns 45000, above HR's average of 42500.
- Kiran earns 40000, below HR's average.
- Sneha earns 65000, equal to Finance's average, so she does not qualify.

Correct output:

| name  | department  | salary |
| ----- | ----------- | ------ |
| Meera | Engineering | 75000  |
| Priya | HR          | 45000  |

How does it work?

1. The outer query considers an employee.
2. The inner query finds that employee's department.
3. It calculates the average salary for that department.
4. The outer query compares the employee's salary with the department average.
5. This comparison happens for each employee.

The inner query depends on `E.department`, which comes from the outer query. That's why it is correlated.

## **IN vs EXISTS**

Both IN and EXISTS are used to test whether matching records exist.

Consider two tables.

**Employees**

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 101         | Ravi  | 10            |
| 102         | Priya | 20            |
| 103         | Arjun | 10            |
| 104         | Sneha | 30            |

**Departments**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |

### **IN**

Find employees whose department exists in the Departments table.

```
SELECT *
FROM Employees
WHERE department_id IN (
    SELECT department_id
    FROM Departments
);
```

Output: Ravi, Priya and Arjun.

### **EXISTS**

```
SELECT *
FROM Employees E
WHERE EXISTS (
    SELECT 1
    FROM Departments D
    WHERE D.department_id = E.department_id
);
```

Output: Ravi, Priya and Arjun.

How does EXISTS work?

- It checks whether the inner query returns at least one row.
- If a matching row exists, EXISTS returns TRUE.
- If no matching row exists, EXISTS returns FALSE.

Why write `SELECT 1`?

Because EXISTS only checks whether a row exists. It does not need the actual column values.

### **NOT EXISTS**

Find employees whose department does not exist.

```
SELECT *
FROM Employees E
WHERE NOT EXISTS (
    SELECT 1
    FROM Departments D
    WHERE D.department_id = E.department_id
);
```

Output:

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 104         | Sneha | 30            |

This is a common anti-join pattern.

### **IN vs EXISTS comparison**

| IN                                                                  | EXISTS                                                  |
| ------------------------------------------------------------------- | ------------------------------------------------------- |
| Checks whether a value matches a value in a result set              | Checks whether at least one matching row exists         |
| Often used for value membership                                     | Often used for correlated existence checks              |
| NULL values in the result require care, especially with NOT IN      | EXISTS checks row existence                             |
| Optimizers often transform either form into similar execution plans | Performance depends on the query and database optimizer |

Important interview point: Do not claim EXISTS is always faster than IN. Modern database optimizers often produce similar plans.

## **ANY and ALL operators**

These operators compare a value against multiple values returned by a subquery.

We'll use this table:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 60000  |
| 102         | Priya | HR          | 45000  |
| 103         | Arjun | Engineering | 55000  |
| 104         | Sneha | Finance     | 65000  |
| 105         | Kiran | HR          | 40000  |
| 106         | Meera | Engineering | 75000  |

### **ANY**

ANY means the comparison must be TRUE for at least one value returned by the subquery.

Example:

```
SELECT *
FROM Employees
WHERE salary > ANY (
    SELECT salary
    FROM Employees
    WHERE department = 'HR'
);
```

HR salaries are:

```
45000, 40000
```

The condition is:

```
salary > 45000 OR salary > 40000
```

It is enough for the salary to be greater than at least one HR salary.

Output:

| name  | salary |
| ----- | ------ |
| Ravi  | 60000  |
| Arjun | 55000  |
| Sneha | 65000  |
| Meera | 75000  |

### **ALL**

ALL means the comparison must be TRUE for every value returned by the subquery.

```
SELECT *
FROM Employees
WHERE salary > ALL (
    SELECT salary
    FROM Employees
    WHERE department = 'HR'
);
```

The condition becomes:

```
salary > 45000 AND salary > 40000
```

The salary must be greater than both HR salaries.

Output is again Ravi, Arjun, Sneha and Meera.

In this example, ANY and ALL produce the same result because the highest HR salary is 45000 and every qualifying employee earns more than that.

Let's make the distinction clearer.

| Salary | Greater than ANY (45000, 40000) | Greater than ALL (45000, 40000) |
| ------ | ------------------------------- | ------------------------------- |
| 50000  | TRUE                            | TRUE                            |
| 43000  | TRUE                            | FALSE                           |
| 40000  | FALSE                           | FALSE                           |
| 60000  | TRUE                            | TRUE                            |

Remember:

- `> ANY` means greater than at least one value.
- `> ALL` means greater than every value.

With an empty subquery result, ANY evaluates to FALSE and ALL evaluates to TRUE under SQL's quantified comparison rules.

## **Subquery vs JOIN**

Both can solve similar problems, but their structure differs.

Find employees belonging to Engineering.

Using a JOIN:

```
SELECT E.name
FROM Employees E
JOIN Departments D
ON E.department_id = D.department_id
WHERE D.department_name = 'Engineering';
```

Using a subquery:

```
SELECT name
FROM Employees
WHERE department_id = (
    SELECT department_id
    FROM Departments
    WHERE department_name = 'Engineering'
);
```

Both return the Engineering employees, assuming department_name is unique.

Use JOIN when you need columns from multiple tables. Use a subquery when the result of one query naturally acts as a condition or input for another.

## **Solved interview questions**

**What is a subquery?**

A query nested inside another SQL query.

**What is the difference between a scalar and multi-row subquery?**

A scalar subquery returns one value. A multi-row subquery returns multiple rows.

**What is a correlated subquery?**

A subquery that references a column from the outer query.

**Does a correlated subquery always execute separately for every outer row?**

Not necessarily. That is a useful conceptual way to understand it, but the database optimizer might transform it into a different execution plan.

**What is the difference between IN and EXISTS?**

IN checks value membership. EXISTS checks whether a matching row exists.

**What is the difference between ANY and ALL?**

ANY requires at least one comparison to be TRUE. ALL requires every comparison to be TRUE.

**Why is NOT IN dangerous when a subquery returns NULL?**

Because SQL's three-valued logic can make the comparison UNKNOWN, preventing expected rows from being returned. NOT EXISTS is often a safer alternative.

## **Important interview queries**

### **Find the second-highest distinct salary**

```
SELECT MAX(salary)
FROM Employees
WHERE salary < (
    SELECT MAX(salary)
    FROM Employees
);
```

Explanation:

- Inner query finds the highest salary.
- Outer query finds the maximum salary below it.

### **Find employees earning more than their department average**

```
SELECT E.name, E.salary, E.department
FROM Employees E
WHERE E.salary > (
    SELECT AVG(E2.salary)
    FROM Employees E2
    WHERE E2.department = E.department
);
```

### **Find departments that have at least one employee**

```
SELECT *
FROM Departments D
WHERE EXISTS (
    SELECT 1
    FROM Employees E
    WHERE E.department_id = D.department_id
);
```

### **Find employees who do not belong to any valid department**

```
SELECT *
FROM Employees E
WHERE NOT EXISTS (
    SELECT 1
    FROM Departments D
    WHERE D.department_id = E.department_id
);
```

## **Revision**

| Concept             | Meaning                         |
| ------------------- | ------------------------------- |
| Subquery            | Query inside another query      |
| Scalar subquery     | Returns one value               |
| Multi-row subquery  | Returns multiple rows           |
| Correlated subquery | Depends on outer query          |
| IN                  | Checks value membership         |
| EXISTS              | Checks row existence            |
| NOT EXISTS          | Checks absence of matching rows |
| ANY                 | At least one comparison is TRUE |
| ALL                 | Every comparison is TRUE        |

## **DBMS: SQL Set Operations**

Set operations combine the results of two or more SELECT queries into one result.

For example, suppose you have two employee tables:

- `CurrentEmployees`: employees currently working in the company.
- `FormerEmployees`: employees who left the company.

You want to combine their records. Set operations help you do this.

### **Rules for set operations**

Before combining query results, SQL checks a few conditions:

- Both SELECT queries must return the same number of columns.
- Corresponding columns must have compatible data types.
- Columns must appear in the same order.
- The column names in the final output generally come from the first SELECT query.

Consider these tables.

**CurrentEmployees**

| employee_id | name  |
| ----------- | ----- |
| 101         | Ravi  |
| 102         | Priya |
| 103         | Arjun |

**FormerEmployees**

| employee_id | name  |
| ----------- | ----- |
| 102         | Priya |
| 104         | Sneha |
| 105         | Kiran |

Notice that Priya appears in both tables.

## **UNION**

UNION combines results and removes duplicate rows.

```
SELECT employee_id, name
FROM CurrentEmployees

UNION

SELECT employee_id, name
FROM FormerEmployees;
```

Output:

| employee_id | name  |
| ----------- | ----- |
| 101         | Ravi  |
| 102         | Priya |
| 103         | Arjun |
| 104         | Sneha |
| 105         | Kiran |

Priya appears only once.

Important: UNION removes duplicate rows based on the entire selected row, not only one column.

For example, these are different rows:

| employee_id | name  |
| ----------- | ----- |
| 102         | Priya |
| 110         | Priya |

Both remain in the UNION result because the complete rows differ.

## **UNION ALL**

UNION ALL combines results without removing duplicates.

```
SELECT employee_id, name
FROM CurrentEmployees

UNION ALL

SELECT employee_id, name
FROM FormerEmployees;
```

Output:

| employee_id | name  |
| ----------- | ----- |
| 101         | Ravi  |
| 102         | Priya |
| 103         | Arjun |
| 102         | Priya |
| 104         | Sneha |
| 105         | Kiran |

Priya appears twice.

### **UNION vs UNION ALL**

| UNION                            | UNION ALL                                                 |
| -------------------------------- | --------------------------------------------------------- |
| Removes duplicate rows           | Keeps duplicate rows                                      |
| Performs duplicate elimination   | Does not perform duplicate elimination                    |
| Often requires more processing   | Often requires less processing                            |
| Use when you need unique results | Use when duplicates are meaningful or should be preserved |

Interview point: UNION ALL is often faster because the database does not need to eliminate duplicates. Actual performance depends on the database and execution plan.

## **INTERSECT**

INTERSECT returns only rows that appear in both query results.

```
SELECT employee_id, name
FROM CurrentEmployees

INTERSECT

SELECT employee_id, name
FROM FormerEmployees;
```

Output:

| employee_id | name  |
| ----------- | ----- |
| 102         | Priya |

Priya is the only complete row present in both results.

Think of it as finding the common records.

**Set relationship**

The overlapping area represents the INTERSECT result.

Note: INTERSECT is supported by PostgreSQL, SQL Server and Oracle. MySQL 8.0.31 and later also support it.

## **EXCEPT**

EXCEPT returns rows from the first query that do not appear in the second query.

```
SELECT employee_id, name
FROM CurrentEmployees

EXCEPT

SELECT employee_id, name
FROM FormerEmployees;
```

Output:

| employee_id | name  |
| ----------- | ----- |
| 101         | Ravi  |
| 103         | Arjun |

These employees appear in CurrentEmployees but not in FormerEmployees.

The order matters.

Reverse the queries:

```
SELECT employee_id, name
FROM FormerEmployees

EXCEPT

SELECT employee_id, name
FROM CurrentEmployees;
```

Output:

| employee_id | name  |
| ----------- | ----- |
| 104         | Sneha |
| 105         | Kiran |

The result changes because EXCEPT is directional.

**Oracle terminology:** Oracle uses `MINUS` for this operation.

## **Visual comparison**

Using our two employee tables:

| Operation             | Result                                  |
| --------------------- | --------------------------------------- |
| UNION                 | Ravi, Priya, Arjun, Sneha, Kiran        |
| UNION ALL             | Ravi, Priya, Arjun, Priya, Sneha, Kiran |
| INTERSECT             | Priya                                   |
| Current EXCEPT Former | Ravi, Arjun                             |
| Former EXCEPT Current | Sneha, Kiran                            |

## **ORDER BY with set operations**

You can sort the final combined result.

```
SELECT employee_id, name
FROM CurrentEmployees

UNION

SELECT employee_id, name
FROM FormerEmployees

ORDER BY name ASC;
```

This sorts the combined result alphabetically.

In general, put ORDER BY at the end of the complete set-operation query. If you need to sort individual parts, use subqueries or derived tables.

## **Can we use WHERE with set operations?**

Yes. Each SELECT query can have its own WHERE clause.

Example: Combine employees with salaries above 50000 from two tables.

```
SELECT employee_id, name
FROM CurrentEmployees
WHERE salary > 50000

UNION

SELECT employee_id, name
FROM FormerEmployees
WHERE salary > 50000;
```

Each query filters its own rows before the results are combined.

## **Set operations vs JOIN**

This is a common interview distinction.

JOIN combines columns from different tables by matching related rows.

Set operations combine rows from different query results.

| JOIN                                    | Set operations                                |
| --------------------------------------- | --------------------------------------------- |
| Combines columns horizontally           | Combines rows vertically                      |
| Uses matching conditions such as ON     | Uses compatible SELECT results                |
| Can return columns from multiple tables | Returns corresponding columns from each query |
| Example: Employee with department name  | Example: Current and former employees         |

Example of JOIN:

```
SELECT E.name, D.department_name
FROM Employees E
JOIN Departments D
ON E.department_id = D.department_id;
```

Example of UNION:

```
SELECT name FROM CurrentEmployees
UNION
SELECT name FROM FormerEmployees;
```

## **Solved interview questions**

**What is the difference between UNION and UNION ALL?**

UNION removes duplicate rows. UNION ALL preserves them.

**Does UNION remove duplicates based on one column or all selected columns?**

It compares the entire selected row.

**What happens if the two SELECT queries return different numbers of columns?**

The database raises an error because the results are incompatible.

**Does INTERSECT return duplicate rows?**

By default, no. It returns distinct common rows. Some databases support `INTERSECT ALL` to preserve duplicate occurrences.

**Is EXCEPT order-dependent?**

Yes. `A EXCEPT B` differs from `B EXCEPT A`.

**Can set operations combine tables with different column names?**

Yes. Corresponding columns need compatible data types and positions, not identical names.

**Which operation is generally faster, UNION or UNION ALL?**

UNION ALL often requires less work because it does not eliminate duplicates.

## **More solved SQL problems**

### **Find employees appearing in both tables**

```
SELECT employee_id
FROM CurrentEmployees

INTERSECT

SELECT employee_id
FROM FormerEmployees;
```

### **Find employees appearing only in the current table**

```
SELECT employee_id
FROM CurrentEmployees

EXCEPT

SELECT employee_id
FROM FormerEmployees;
```

### **Combine customer email lists without duplicates**

```
SELECT email
FROM Customers_2025

UNION

SELECT email
FROM Customers_2026;
```

### **Combine sales records while preserving every occurrence**

```
SELECT product_id, amount
FROM Sales_January

UNION ALL

SELECT product_id, amount
FROM Sales_February;
```

This preserves repeated transactions, which matters when each row represents a separate sale.

## **Quick revision**

| Operation | Purpose                                   | Removes duplicates? |
| --------- | ----------------------------------------- | ------------------- |
| UNION     | Combines results                          | Yes                 |
| UNION ALL | Combines results                          | No                  |
| INTERSECT | Finds common rows                         | Yes, by default     |
| EXCEPT    | Finds rows in first result but not second | Yes, by default     |
| MINUS     | Oracle equivalent of EXCEPT               | Yes, by default     |

## **DBMS: Database Normalization**

Normalization is one of the most important DBMS topics for technical interviews.

It helps you design databases without unnecessary data duplication.

Let's understand it from the beginning.

### **What is normalization?**

Normalization is the process of organizing database tables to:

- Reduce duplicate data.
- Prevent data inconsistencies.
- Improve data integrity.
- Make insertions, updates and deletions safer.

Consider this table:

| student_id | student_name | course_id | course_name | instructor |
| ---------- | ------------ | --------- | ----------- | ---------- |
| 1          | Ravi         | C101      | Java        | Kumar      |
| 2          | Priya        | C102      | Python      | Meena      |
| 3          | Arjun        | C101      | Java        | Kumar      |
| 4          | Sneha        | C103      | SQL         | Kumar      |

Notice that Java and Kumar appear more than once.

This creates unnecessary duplication.

Suppose the instructor's name changes from Kumar to Kiran. You must update every row containing Kumar.

If you miss one row, your database becomes inconsistent.

Normalization helps prevent such problems.

## **Database anomalies**

Before learning normal forms, understand three problems caused by poorly designed tables.

### **Update anomaly**

The same information appears in multiple rows.

If Kumar changes his name to Kiran, you must update every occurrence.

If one row remains unchanged, the database contains inconsistent information.

### **Insertion anomaly**

You cannot insert certain information without inserting unrelated information.

For example, suppose you want to add a new course, C104, but no student has enrolled yet.

In a combined student-course table, you might be forced to insert NULL values for student details.

This is an insertion anomaly.

### **Deletion anomaly**

Deleting one record accidentally removes other useful information.

Suppose Sneha is the only student enrolled in SQL.

If you delete Sneha's enrollment row, you also lose the only record of the SQL course and its instructor.

This is a deletion anomaly.

**Three database anomalies**

**Update anomaly**

The same fact needs multiple updates.

**Insertion anomaly**

You cannot add one fact independently.

**Deletion anomaly**

Deleting one fact removes another useful fact.

## **Functional dependency**

Functional dependency is the foundation of normalization.

Suppose you have:

| employee_id | employee_name | department  |
| ----------- | ------------- | ----------- |
| 101         | Ravi          | Engineering |
| 102         | Priya         | HR          |
| 103         | Arjun         | Engineering |

Every employee ID identifies exactly one employee name and one department.

We write:

employee_id -> employee_name

employee_id -> department

The arrow means "determines".

In simple words:

If you know the employee ID, you know the employee's name and department.

Here:

- employee_id is the determinant.
- employee_name and department are dependent attributes.

Another example:

| course_id | course_name | instructor |
| --------- | ----------- | ---------- |
| C101      | Java        | Kumar      |
| C102      | Python      | Meena      |
| C103      | SQL         | Kumar      |

We can write:

course_id -> course_name, instructor

A course ID determines its course name and instructor, assuming each course has one instructor.

### **Important functional dependency rules**

Consider these examples:

- `employee_id → employee_name`: valid if employee IDs are unique.
- `course_id → instructor`: valid if each course has one instructor.
- `employee_name → employee_id`: not necessarily valid because two employees might share a name.

A functional dependency is based on the data model's rules, not merely the values you happen to see in a small sample.

## **First Normal Form (1NF)**

A table is in First Normal Form when:

- Every cell contains a single atomic value.
- There are no repeating groups or arrays inside a column.
- Each row can be identified uniquely.

Consider this table:

| student_id | student_name | phone_numbers          |
| ---------- | ------------ | ---------------------- |
| 1          | Ravi         | 9876543210, 9123456780 |
| 2          | Priya        | 9988776655             |

The phone_numbers column contains multiple values in one cell.

This violates 1NF.

### **Convert it into 1NF**

One approach is to create a separate row for each phone number.

| student_id | student_name | phone_number |
| ---------- | ------------ | ------------ |
| 1          | Ravi         | 9876543210   |
| 1          | Ravi         | 9123456780   |
| 2          | Priya        | 9988776655   |

Now each cell contains one value.

However, this design repeats student information. We can improve it by separating the data into two tables.

**Students**

| student_id | student_name |
| ---------- | ------------ |
| 1          | Ravi         |
| 2          | Priya        |

**StudentPhones**

| student_id | phone_number |
| ---------- | ------------ |
| 1          | 9876543210   |
| 1          | 9123456780   |
| 2          | 9988776655   |

The `student_id` in StudentPhones is a foreign key referencing Students.

This design avoids repeating the student's name for every phone number.

## **Second Normal Form (2NF)**

A table is in Second Normal Form when:

- It is already in 1NF.
- Every non-key attribute depends on the whole candidate key, not just part of a composite candidate key.

The second rule is important.

First understand a composite key.

A composite key uses two or more columns together to identify a row.

Consider this table:

**StudentCourses**

| student_id | course_id | student_name | course_name | marks |
| ---------- | --------- | ------------ | ----------- | ----- |
| 1          | C101      | Ravi         | Java        | 85    |
| 1          | C102      | Ravi         | Python      | 90    |
| 2          | C101      | Priya        | Java        | 78    |

Assume a student can enroll in multiple courses, and each student-course combination is unique.

The composite primary key is:

(student_id, course_id)

Now examine the dependencies:

student_id -> student_name

course_id -> course_name

(student_id, course_id) -> marks

Here is the problem:

- student_name depends only on student_id.
- course_name depends only on course_id.
- marks depends on the complete composite key.

The first two are called partial dependencies.

They violate 2NF.

### **Convert the table into 2NF**

Separate the information into three tables.

**Students**

| student_id | student_name |
| ---------- | ------------ |
| 1          | Ravi         |
| 2          | Priya        |

**Courses**

| course_id | course_name |
| --------- | ----------- |
| C101      | Java        |
| C102      | Python      |

**StudentCourses**

| student_id | course_id | marks |
| ---------- | --------- | ----- |
| 1          | C101      | 85    |
| 1          | C102      | 90    |
| 2          | C101      | 78    |

Now:

- Student name depends on student_id.
- Course name depends on course_id.
- Marks depend on both student_id and course_id.

The partial dependencies are removed.

Important: If a table has no composite candidate key, it cannot have a partial dependency on part of such a key. If it is already in 1NF, it satisfies 2NF.

## **Third Normal Form (3NF)**

A table is in Third Normal Form when:

- It is already in 2NF.
- It has no transitive dependency of a non-key attribute on a candidate key.

Let's understand transitive dependency.

Consider this table:

| employee_id | employee_name | department_id | department_name |
| ----------- | ------------- | ------------- | --------------- |
| 101         | Ravi          | 10            | Engineering     |
| 102         | Priya         | 20            | HR              |
| 103         | Arjun         | 10            | Engineering     |

Dependencies:

employee_id -> department_id

department_id -> department_name

Therefore:

employee_id -> departmen_name

through department_id.

This is a transitive dependency.

The employee ID determines the department name indirectly through department_id.

The department name belongs to the department, not to the employee. Repeating it for every employee creates duplication.

### **Convert it into 3NF**

Create two tables.

**Employees**

| employee_id | employee_name | department_id |
| ----------- | ------------- | ------------- |
| 101         | Ravi          | 10            |
| 102         | Priya         | 20            |
| 103         | Arjun         | 10            |

**Departments**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |

Now department_name is stored once in the Departments table.

The Employees table references it using department_id.

This removes the transitive dependency.

### **Difference between 2NF and 3NF**

| 2NF                                                  | 3NF                                                                       |
| ---------------------------------------------------- | ------------------------------------------------------------------------- |
| Removes partial dependencies                         | Removes transitive dependencies                                           |
| Relevant when a candidate key is composite           | Relevant to dependencies through non-key attributes                       |
| Non-key attributes depend on the whole candidate key | Non-key attributes depend on candidate keys without transitive dependency |

## **Boyce-Codd Normal Form (BCNF)**

BCNF is a stricter version of 3NF.

A table is in BCNF when:

For every non-trivial functional dependency:

X -> Y

X must be a super key.

In simple terms:

Every determinant must be a super key.

Let's use an example.

Consider this table:

| student | course | instructor |
| ------- | ------ | ---------- |
| Ravi    | Java   | Kumar      |
| Priya   | Java   | Kumar      |
| Ravi    | Python | Meena      |

Assume these rules:

- A student can take multiple courses.
- Each instructor teaches exactly one course.
- A course can have multiple instructors.
- Each student has one instructor for each course.

Functional dependencies:

(student, course) -> instructor

instructor -> course

Candidate keys are:

- `(student, course)`
- `(student, instructor)`

Why is `(student, instructor)` a candidate key?

Because the instructor determines the course. Knowing the student and instructor therefore determines the complete row.

Now look at:

instructor -> course

The instructor determines the course, but instructor alone is not a super key because multiple students can have the same instructor.

Therefore, this dependency violates BCNF.

### **Convert it into BCNF**

Decompose the table into two tables.

**InstructorCourses**

| instructor | course |
| ---------- | ------ |
| Kumar      | Java   |
| Meena      | Python |

**StudentInstructors**

| student | instructor |
| ------- | ---------- |
| Ravi    | Kumar      |
| Priya   | Kumar      |
| Ravi    | Meena      |

Now the instructor determines the course in InstructorCourses, where instructor is the key.

In StudentInstructors, the pair `(student, instructor)` identifies a row.

This decomposition satisfies BCNF under the stated dependencies.

## **Normal Forms comparison**

| Normal Form | Main requirement                                                          |
| ----------- | ------------------------------------------------------------------------- |
| 1NF         | Atomic values, no repeating groups                                        |
| 2NF         | 1NF and no partial dependency of non-key attributes on a candidate key    |
| 3NF         | 2NF and no transitive dependency of non-key attributes on a candidate key |
| BCNF        | Every determinant of a non-trivial functional dependency is a super key   |

A useful memory aid:

- 1NF: One value per cell.
- 2NF: Depend on the whole key.
- 3NF: Depend on the key, not on another non-key attribute.
- BCNF: Every determinant must be a super key.

## **Denormalization**

Normalization reduces duplication. But sometimes highly normalized databases require many JOINs to retrieve information.

Denormalization deliberately introduces some redundancy to improve read performance or simplify queries.

Example:

A reporting table stores:

| order_id | customer_name | product_name | amount |
| -------- | ------------- | ------------ | ------ |
| 501      | Ravi          | Laptop       | 60000  |
| 502      | Ravi          | Mouse        | 1000   |

Customer information might already exist in a separate Customers table.

The reporting table repeats customer_name to make reporting queries simpler.

This is denormalization.

Trade-off:

| Normalization                           | Denormalization                                     |
| --------------------------------------- | --------------------------------------------------- |
| Reduces redundancy                      | Allows controlled redundancy                        |
| Improves consistency                    | Requires careful synchronization                    |
| Often needs more JOINs                  | Often simplifies read queries                       |
| Good for maintaining transactional data | Often useful for reporting and read-heavy workloads |

Denormalization should be a deliberate design decision, not a default.

## **Solved interview questions**

**Why do we normalize databases?**

To reduce redundant data and prevent insertion, update and deletion anomalies.

**What is a functional dependency?**

A relationship where one attribute or group of attributes determines another attribute or group of attributes.

**What is a partial dependency?**

A non-key attribute depends on only part of a composite candidate key.

**What is a transitive dependency?**

A dependency where a key determines a non-key attribute through another attribute.

**Can a table be in 3NF but not BCNF?**

Yes. BCNF is stricter than 3NF. The instructor-course example above demonstrates this.

**Does normalization always improve performance?**

No. It improves data organization and consistency. It might increase JOINs, so some systems use controlled denormalization for read performance.

**What is the difference between 3NF and BCNF?**

3NF allows certain dependencies where the dependent attribute is prime, meaning it belongs to at least one candidate key. BCNF requires every determinant to be a super key.

## **Final revision example**

Suppose you have this table:

| order_id | customer_id | customer_name | product_id | product_name |
| -------- | ----------- | ------------- | ---------- | ------------ |
| 501      | 10          | Ravi          | 201        | Laptop       |
| 502      | 10          | Ravi          | 202        | Mouse        |
| 503      | 20          | Priya         | 201        | Laptop       |

A more normalized design separates the information.

**Customers**

| customer_id | customer_name |
| ----------- | ------------- |
| 10          | Ravi          |
| 20          | Priya         |

**Products**

| product_id | product_name |
| ---------- | ------------ |
| 201        | Laptop       |
| 202        | Mouse        |

**Orders**

| order_id | customer_id |
| -------- | ----------- |
| 501      | 10          |
| 502      | 10          |
| 503      | 20          |

**OrderItems**

| order_id | product_id |
| -------- | ---------- |
| 501      | 201        |
| 502      | 202        |
| 503      | 201        |

This design stores customer and product information separately. Orders reference customers, and OrderItems connect orders with products.

In a real order system, OrderItems would also store fields such as quantity and price at the time of purchase.

## **DBMS: Transactions and ACID Properties**

Transactions are a core DBMS concept. They are especially important in banking, payment systems, e-commerce and other applications where data must remain correct.

### **What is a database transaction?**

A transaction is a group of database operations treated as one logical unit of work.

Consider a bank transfer.

Ravi wants to transfer ₹5,000 to Priya.

The database must perform two operations:

- Deduct ₹5,000 from Ravi's account.
- Add ₹5,000 to Priya's account.

Suppose Ravi has ₹20,000 and Priya has ₹10,000.

Before the transfer:

| Account | Balance |
| ------- | ------- |
| Ravi    | ₹20,000 |
| Priya   | ₹10,000 |
| Total   | ₹30,000 |

After the transfer:

| Account | Balance |
| ------- | ------- |
| Ravi    | ₹15,000 |
| Priya   | ₹15,000 |
| Total   | ₹30,000 |

The total money remains ₹30,000.

But what if the database deducts ₹5,000 from Ravi and then crashes before adding it to Priya?

Ravi loses ₹5,000, but Priya receives nothing.

This is an inconsistent result.

A transaction ensures that both operations succeed together or neither operation takes effect.

## **SQL transaction example**

Assume we have an Accounts table.

| account_id | account_holder | balance |
| ---------- | -------------- | ------- |
| 101        | Ravi           | 20000   |
| 102        | Priya          | 10000   |

A transaction looks like this:

```
BEGIN TRANSACTION;

UPDATE Accounts
SET balance = balance - 5000
WHERE account_id = 101;

UPDATE Accounts
SET balance = balance + 5000
WHERE account_id = 102;

COMMIT;
```

What happens?

- `BEGIN TRANSACTION` starts the transaction.
- First UPDATE deducts ₹5,000.
- Second UPDATE adds ₹5,000.
- `COMMIT` permanently commits the transaction.

If an error occurs before the commit, the application or database can roll back the transaction.

```
ROLLBACK;
```

This cancels the uncommitted changes.

Syntax note: PostgreSQL and SQL Server support `BEGIN TRANSACTION`. MySQL commonly uses `START TRANSACTION`. PostgreSQL also accepts `BEGIN`.

## **ACID properties**

ACID represents four properties that help transactions remain reliable.

# **ACID**

# **A**

**Atomicity**

All operations succeed or none do.

# **C**

**Consistency**

The database moves from one valid state to another.

# **I**

**Isolation**

Concurrent transactions do not interfere improperly.

# **D**

**Durability**

Committed changes survive failures.

Let's understand each property.

### **Atomicity**

Atomicity means a transaction is treated as one indivisible unit.

Either all its operations succeed or none of them take effect.

Example:

```
BEGIN TRANSACTION;

UPDATE Accounts
SET balance = balance - 5000
WHERE account_id = 101;

UPDATE Accounts
SET balance = balance + 5000
WHERE account_id = 102;

COMMIT;
```

Suppose the first UPDATE succeeds, but the second UPDATE fails.

The transaction must not leave Ravi's account with a reduced balance.

The transaction is rolled back.

This protects the transfer from partial completion.

Remember:

Atomicity = All or nothing.

### **Consistency**

Consistency means every successfully committed transaction preserves the database's defined integrity rules.

Suppose the database requires account balances to remain non-negative.

We can enforce this with a CHECK constraint:

```
CREATE TABLE Accounts (
    account_id INT PRIMARY KEY,
    account_holder VARCHAR(100),
    balance DECIMAL(12, 2) CHECK (balance >= 0)
);
```

Now consider an attempt to reduce Ravi's balance from ₹2,000 to ₹7,000.

```
UPDATE Accounts
SET balance = balance - 7000
WHERE account_id = 101;
```

The resulting balance would be negative.

The CHECK constraint rejects the update.

Consistency means the database must preserve its declared rules before and after a successful transaction.

Remember:

Consistency = Valid state to valid state.

### **Isolation**

Isolation controls how concurrent transactions interact.

Suppose two users access the same bank account at almost the same time.

The database must prevent their operations from producing incorrect results.

Consider this situation:

- Ravi's balance is ₹10,000.
- Transaction T1 reads ₹10,000.
- Transaction T2 also reads ₹10,000.
- T1 withdraws ₹3,000.
- T2 withdraws ₹2,000.

If both transactions independently calculate from the original balance and overwrite each other's results, one withdrawal might be lost.

This is called a lost update.

Isolation mechanisms such as locks and MVCC help prevent such problems.

We'll study these mechanisms in detail in the next concurrency-control lesson.

Remember:

Isolation = Concurrent transactions behave safely.

### **Durability**

Durability means once a transaction commits successfully, its changes survive a system crash or restart.

Suppose Ravi transfers ₹5,000 to Priya.

The database confirms COMMIT.

Immediately afterward, the server crashes.

After recovery, the committed transfer must still be reflected in the database.

Database systems use mechanisms such as transaction logs and recovery procedures to provide durability.

Remember:

Durability = Committed means permanent, even after a crash.

## **Transaction states**

A transaction moves through different states during its execution.

## **Transaction lifecycle**

**Active**

Transaction is executing

**Partially committed**

Final statement has executed

**Committed**

Transaction successfully completed

Failure path:

**Active or partially committed**

**Failed**

An error or failure occurs

**Aborted**

Changes are rolled back

There are five commonly discussed states:

| State               | Meaning                                                          |
| ------------------- | ---------------------------------------------------------------- |
| Active              | Transaction is executing                                         |
| Partially committed | Last statement has executed, but commit is not yet fully secured |
| Committed           | Transaction completed successfully                               |
| Failed              | Transaction cannot continue                                      |
| Aborted             | Transaction has been rolled back                                 |

A transaction that is aborted might be restarted or terminated.

## **COMMIT, ROLLBACK and SAVEPOINT**

These are important SQL transaction commands.

### **COMMIT**

Saves the transaction's changes.

```
BEGIN TRANSACTION;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 101;

COMMIT;
```

The change is committed.

### **ROLLBACK**

Cancels uncommitted transaction changes.

```
BEGIN TRANSACTION;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 101;

ROLLBACK;
```

The balance returns to its previous value, assuming the update was part of the uncommitted transaction.

### **SAVEPOINT**

Creates a point inside a transaction to which you can roll back.

```
BEGIN TRANSACTION;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 101;

SAVEPOINT first_update;

UPDATE Accounts
SET balance = balance + 1000
WHERE account_id = 102;

ROLLBACK TO SAVEPOINT first_update;

COMMIT;
```

What happens?

- First UPDATE deducts ₹1,000 from account 101.
- A savepoint is created.
- Second UPDATE adds ₹1,000 to account 102.
- Rollback to the savepoint cancels the second UPDATE.
- COMMIT preserves the first UPDATE.

Final result: account 101 loses ₹1,000, while account 102 remains unchanged.

Note: Transaction syntax and savepoint behavior vary slightly by database. The example illustrates standard savepoint behavior.

## **Autocommit**

Many database clients enable autocommit by default.

Autocommit means each individual SQL statement is committed automatically when it succeeds, unless you explicitly start a transaction.

Example:

```
UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 101;
```

With autocommit enabled, this statement commits automatically.

If you need multiple statements to succeed together, use an explicit transaction.

## **Nested transactions and savepoints**

A common interview question:

Are nested transactions and savepoints the same?

No.

A savepoint lets you roll back part of a transaction without rolling back everything.

True independently committed nested transactions are not supported in the same way by many relational databases. Some systems offer nested transaction-like features, but their semantics differ.

For most SQL interview questions, understand SAVEPOINT first.

## **Solved interview scenarios**

### **Scenario: A banking transfer fails halfway**

Ravi's account is debited, but the server crashes before Priya's account is credited.

Which ACID property addresses this?

Answer: Atomicity.

The transaction must not leave a partial transfer committed. Recovery mechanisms help restore the transaction to a consistent state.

### **Scenario: A committed payment disappears after a restart**

Which ACID property is violated?

Answer: Durability.

A committed payment must survive a crash.

### **Scenario: Two users update the same account simultaneously**

Which ACID property is relevant?

Answer: Isolation.

The database must control concurrent operations to avoid incorrect results.

### **Scenario: An account balance becomes negative despite a non-negative balance rule**

Which ACID property is violated?

Answer: Consistency.

The transaction failed to preserve a database integrity constraint.

### **Scenario: A transaction updates two tables, but only one update succeeds**

Which ACID property is relevant?

Answer: Atomicity.

Both updates must succeed together or be rolled back.

## **ACID vs transaction commands**

Do not confuse ACID properties with SQL commands.

| ACID property | What it guarantees                 |
| ------------- | ---------------------------------- |
| Atomicity     | All operations or none             |
| Consistency   | Integrity rules remain satisfied   |
| Isolation     | Safe concurrent execution          |
| Durability    | Committed changes survive failures |

| SQL command               | Purpose                           |
| ------------------------- | --------------------------------- |
| BEGIN / START TRANSACTION | Starts a transaction              |
| COMMIT                    | Commits changes                   |
| ROLLBACK                  | Cancels uncommitted changes       |
| SAVEPOINT                 | Creates a rollback point          |
| ROLLBACK TO SAVEPOINT     | Cancels changes after a savepoint |

## **Quick interview revision**

- A transaction is a logical unit of database work.
- ACID stands for Atomicity, Consistency, Isolation and Durability.
- COMMIT saves transaction changes.
- ROLLBACK cancels uncommitted changes.
- SAVEPOINT allows partial rollback.
- Autocommit commits individual successful statements automatically.
- Isolation handles concurrency problems.
- Transaction logs support recovery and durability.

## **DBMS: Concurrency Control and Isolation Levels**

In the previous lesson, we learned that Isolation is one of the four ACID properties.

Now we'll understand how databases handle multiple transactions running at the same time without corrupting data.

This is called concurrency control.

### **What is concurrency?**

Concurrency means multiple transactions execute during overlapping periods.

Consider a bank account with ₹10,000.

Two transactions access it:

- T1 withdraws ₹3,000.
- T2 withdraws ₹2,000.

Both transactions run around the same time.

The expected final balance is:

10000 - 3000 - 2000 = 5000

But without proper concurrency control, the database might produce an incorrect balance.

Let's understand why.

## **Common concurrency problems**

There are four major problems you should know for interviews:

- Lost update
- Dirty read
- Non-repeatable read
- Phantom read

### **Lost update**

A lost update happens when two transactions read the same value and then update it. One transaction overwrites the other's update.

Initial balance: ₹10,000.

**Example: Lost update**

**Transaction T1**

Reads ₹10,000

Calculates ₹7,000

Writes ₹7,000

**Transaction T2**

Reads ₹10,000

Calculates ₹8,000

Writes ₹8,000

T1's update is overwritten by T2.

# **₹8,000**

Incorrect final balance. Expected ₹5,000.

What happened?

1. T1 reads ₹10,000.
2. T2 also reads ₹10,000.
3. T1 calculates ₹7,000.
4. T2 calculates ₹8,000.
5. T1 writes ₹7,000.
6. T2 overwrites it with ₹8,000.

T1's update is lost.

One solution is to use proper locking or atomic database updates.

For example:

```
UPDATE Accounts
SET balance = balance - 3000
WHERE account_id = 101;
```

The database performs the subtraction as an update operation, rather than relying on an application to read, calculate and overwrite a stale balance.

For important financial operations, also validate the available balance and use a transaction.

### **Dirty read**

A dirty read happens when one transaction reads data written by another transaction that has not yet committed.

Example:

Initial balance: ₹10,000.

| Step | Transaction T1             | Transaction T2 |
| ---- | -------------------------- | -------------- |
| 1    | Updates balance to ₹7,000  |                |
| 2    | Has not committed          | Reads ₹7,000   |
| 3    | Rolls back                 |                |
| 4    | Balance returns to ₹10,000 |                |

T2 read ₹7,000 even though T1 eventually rolled back.

That value was never committed.

This is a dirty read.

**Key point:** A transaction must not rely on uncommitted data from another transaction.

### **Non-repeatable read**

A non-repeatable read happens when a transaction reads the same row twice and gets different values because another transaction committed an update between those reads.

Initial balance: ₹10,000.

| Step | Transaction T1              | Transaction T2            |
| ---- | --------------------------- | ------------------------- |
| 1    | Reads balance: ₹10,000      |                           |
| 2    |                             | Updates balance to ₹8,000 |
| 3    |                             | COMMIT                    |
| 4    | Reads balance again: ₹8,000 |                           |

T1 read the same row twice but received different values.

This is a non-repeatable read.

**Key point:** The same row changes between two reads within one transaction.

### **Phantom read**

A phantom read happens when a transaction repeats a query that returns a set of rows, but another transaction inserts or deletes rows matching the query condition.

Suppose T1 runs:

```
SELECT *
FROM Employees
WHERE department = 'Engineering';
```

It receives three employees.

Meanwhile, T2 inserts a new Engineering employee and commits.

T1 executes the same query again.

It now receives four employees.

The additional row is called a phantom row.

**Key point:** The result set changes because matching rows were inserted or deleted by another transaction.

### **Compare all four problems**

| Problem             | What changes?                                     |
| ------------------- | ------------------------------------------------- |
| Lost update         | One transaction overwrites another's update       |
| Dirty read          | A transaction reads uncommitted data              |
| Non-repeatable read | The same row returns a different value            |
| Phantom read        | Repeating a query returns a different set of rows |

## **Isolation levels**

Databases provide isolation levels to control how much one transaction can see changes made by other transactions.

SQL defines four standard isolation levels:

- Read Uncommitted
- Read Committed
- Repeatable Read
- Serializable

As isolation increases, transactions generally get stronger protection from concurrency anomalies. This often reduces concurrency or increases overhead.

### **Read Uncommitted**

This is the weakest isolation level.

A transaction is allowed to read changes made by another transaction before those changes are committed.

It allows dirty reads.

Example:

```
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;

BEGIN TRANSACTION;

SELECT balance
FROM Accounts
WHERE account_id = 101;

COMMIT;
```

If another transaction has updated the balance but has not committed, this transaction might see that uncommitted value.

### **Read Committed**

A transaction reads only committed data.

It prevents dirty reads.

However, another transaction might update a row between two reads.

Example:

```
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

BEGIN TRANSACTION;

SELECT balance
FROM Accounts
WHERE account_id = 101;

-- Another transaction updates and commits the balance.

SELECT balance
FROM Accounts
WHERE account_id = 101;

COMMIT;
```

The two SELECT statements might return different balances.

So Read Committed prevents dirty reads, but it allows non-repeatable reads and, under the standard model, phantom reads.

### **Repeatable Read**

Once a transaction reads a row, another transaction's committed update should not change the value seen by that transaction when it reads the same row again.

It prevents:

- Dirty reads.
- Non-repeatable reads.

Under the SQL standard, phantom reads are still possible.

Example:

```
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;

BEGIN TRANSACTION;

SELECT *
FROM Employees
WHERE department = 'Engineering';

-- Another transaction inserts an Engineering employee and commits.

SELECT *
FROM Employees
WHERE department = 'Engineering';

COMMIT;
```

The standard allows the second query to return an additional row.

Actual behavior differs between database systems. For example, PostgreSQL's Repeatable Read uses snapshot isolation and prevents phantom reads as well.

### **Serializable**

This is the strongest standard isolation level.

Transactions behave as if they executed one after another in some serial order.

It prevents the standard dirty read, non-repeatable read and phantom read anomalies.

Example:

```
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;

BEGIN TRANSACTION;

SELECT *
FROM Employees
WHERE department = 'Engineering';

COMMIT;
```

The database uses locking, serialization checks, or other mechanisms to preserve serializable behavior.

A transaction might have to wait or be aborted and retried if it conflicts with another transaction.

### **Isolation level comparison**

| Isolation level  | Dirty read | Non-repeatable read | Phantom read                |
| ---------------- | ---------- | ------------------- | --------------------------- |
| Read Uncommitted | Possible   | Possible            | Possible                    |
| Read Committed   | Prevented  | Possible            | Possible                    |
| Repeatable Read  | Prevented  | Prevented           | Possible under SQL standard |
| Serializable     | Prevented  | Prevented           | Prevented                   |

Important: This table describes the SQL standard's isolation guarantees. Specific databases implement isolation differently. PostgreSQL, MySQL InnoDB, Oracle and SQL Server have differences in their behavior.

## **Locks in databases**

A lock is a mechanism used by a database to control access to data while transactions execute.

Two important lock types are:

- Shared lock
- Exclusive lock

### **Shared lock**

A shared lock allows a transaction to read data.

Multiple transactions can hold shared locks on the same resource at the same time.

Example:

- T1 reads an account balance.
- T2 also reads the same account balance.
- Both are allowed to read.

Neither transaction is modifying the locked data.

### **Exclusive lock**

An exclusive lock is used when a transaction needs to modify data.

Only one transaction can hold an incompatible exclusive lock on a particular resource at a time.

Example:

- T1 locks an account row for an update.
- T2 wants to update the same row.
- T2 must wait until T1 releases its lock, or its operation is otherwise handled by the database.

### **Shared vs exclusive locks**

| Shared lock                                   | Exclusive lock                                                          |
| --------------------------------------------- | ----------------------------------------------------------------------- |
| Used for reading                              | Used for modifying                                                      |
| Multiple shared locks can coexist             | Conflicts with other incompatible locks                                 |
| Prevents conflicting modifications while held | Prevents conflicting reads or modifications, depending on the lock mode |

SQL databases also use other lock types, such as intention locks, row locks, table locks and range or predicate locks.

### **Example: Locking a row**

In PostgreSQL and MySQL InnoDB, you can use `FOR UPDATE` to request a row lock.

```
BEGIN;

SELECT balance
FROM Accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE Accounts
SET balance = balance - 3000
WHERE account_id = 101;

COMMIT;
```

The row is locked for the transaction's update operation.

If another transaction tries to acquire a conflicting lock on that row, it generally waits until the first transaction finishes.

The exact locking behavior depends on the database and isolation level.

## **Pessimistic vs optimistic concurrency control**

These are two approaches to handling concurrent updates.

### **Pessimistic concurrency control**

Pessimistic means the system assumes conflicts are likely.

It locks data before modifying it.

Example:

```
BEGIN;

SELECT balance
FROM Accounts
WHERE account_id = 101
FOR UPDATE;

UPDATE Accounts
SET balance = balance - 3000
WHERE account_id = 101;

COMMIT;
```

The transaction locks the row before updating it.

Advantages:

- Prevents conflicting updates while the lock is held.
- Useful when conflicts are frequent.

Disadvantages:

- Transactions might wait for locks.
- Long-held locks reduce concurrency.
- Deadlocks are possible.

### **Optimistic concurrency control**

Optimistic means the system assumes conflicts are uncommon.

Transactions proceed without holding long-lived locks during their initial read and computation. Before committing an update, the system checks whether the data has changed.

A common implementation uses a version column.

Suppose the Accounts table contains:

| account_id | balance | version |
| ---------- | ------- | ------- |
| 101        | 10000   | 1       |

The application reads the balance and version.

It then tries to update the row:

```
UPDATE Accounts
SET balance = 7000,
    version = version + 1
WHERE account_id = 101
  AND version = 1;
```

If another transaction has already updated the row, its version will no longer be 1.

The UPDATE affects zero rows.

The application knows its data was stale and must reload the latest value and retry or report a conflict.

Advantages:

- Less waiting for locks in low-conflict workloads.
- Useful when reads are frequent and conflicting writes are uncommon.

Disadvantages:

- Conflicts require retries.
- Repeated conflicts waste work.

### **Compare the approaches**

| Pessimistic                        | Optimistic                                      |
| ---------------------------------- | ----------------------------------------------- |
| Locks before modifying             | Checks for conflicts before accepting an update |
| Assumes conflicts are likely       | Assumes conflicts are uncommon                  |
| Transactions might wait            | Transactions might need retries                 |
| Useful for high-contention updates | Useful for low-contention workloads             |

## **MVCC: Multi-Version Concurrency Control**

MVCC is a database technique that maintains multiple versions of a row.

Instead of making every reader wait for a writer, the database allows readers to access an appropriate version of the data.

Consider this example.

Initial account balance: ₹10,000.

1. T1 starts reading the account.
2. T2 updates the balance to ₹8,000 and commits.
3. T1 continues reading using its database snapshot.

Depending on the isolation level and database, T1 might continue seeing the earlier ₹10,000 version while a new transaction sees ₹8,000.

This reduces conflicts between readers and writers.

### **How MVCC works**

**Example of multiple row versions**

**Older version**

# **₹10,000**

Visible to transactions using an earlier snapshot

Another transaction updates and commits

**Newer version**

# **₹8,000**

Visible to transactions using a newer snapshot

Important points:

- MVCC allows readers and writers to work with less blocking.
- It does not mean writers never need locks.
- Old versions need cleanup when they are no longer needed.
- MVCC is used by PostgreSQL, MySQL InnoDB and other database systems.

### **MVCC vs locking**

| MVCC                            | Traditional locking approach             |
| ------------------------------- | ---------------------------------------- |
| Maintains multiple row versions | Uses locks to control access             |
| Readers often access snapshots  | Readers might wait for conflicting locks |
| Reduces reader-writer blocking  | Blocking is more common                  |
| Requires old-version cleanup    | Requires lock management                 |

Modern relational databases often combine MVCC and locking rather than using only one approach.

## **Deadlocks in concurrency control**

A deadlock happens when two or more transactions wait indefinitely for resources held by each other.

Example:

- T1 locks Row A and requests Row B.
- T2 locks Row B and requests Row A.
- T1 waits for T2.
- T2 waits for T1.

Neither transaction proceeds.

**Deadlock example**

**T1**

Holds Row A

Waits for Row B

**T2**

Holds Row B

Waits for Row A

Deadlock

Neither transaction can continue until the database intervenes.

Databases detect deadlocks and usually abort one transaction to break the cycle. The application might need to retry the aborted transaction.

A common prevention technique is to acquire resources in a consistent order.

We'll study deadlock detection and recovery in more detail in the database recovery lesson.

## **Solved interview questions**

**What is concurrency control?**

Concurrency control manages simultaneous database transactions to preserve data correctness and isolation.

**What is a lost update?**

One transaction overwrites another transaction's update, causing the first update to disappear.

**What is a dirty read?**

Reading data modified by another transaction before it commits.

**What is a non-repeatable read?**

Reading the same row twice within a transaction and getting different values because another transaction committed an update.

**What is a phantom read?**

Repeating a query and receiving a different set of rows because another transaction inserted or deleted matching rows.

**Which isolation level prevents dirty reads?**

Read Committed and stronger isolation levels.

**Which standard isolation level prevents phantom reads?**

Serializable.

**What is MVCC?**

Multi-Version Concurrency Control. It maintains multiple versions of rows so transactions can read consistent snapshots with less reader-writer blocking.

**What is the difference between optimistic and pessimistic concurrency?**

Pessimistic concurrency locks data to prevent conflicts. Optimistic concurrency checks for conflicts when applying updates and retries when necessary.

**Does Repeatable Read always prevent phantom reads?**

No. The SQL standard permits phantom reads at Repeatable Read. Some database implementations provide stronger guarantees.

## **Practical scenario**

A ticket-booking application has one seat remaining.

Two users try to book it simultaneously.

Without concurrency control:

1. User A checks availability. One seat is available.
2. User B checks availability. One seat is available.
3. User A books the seat.
4. User B also books the seat.

Now two users have booked the same seat.

A database transaction with suitable locking or another concurrency-safe mechanism prevents this.

For example, an atomic conditional update:

```
UPDATE Seats
SET status = 'BOOKED'
WHERE seat_id = 101
  AND status = 'AVAILABLE';
```

The application checks the number of affected rows.

- One affected row means the booking succeeded.
- Zero affected rows means another transaction already booked the seat or it was unavailable.

This is a practical way to prevent double booking. The application should also commit the booking and related payment or reservation records within an appropriately designed transaction.

## **Final revision**

| Concept                 | Remember                                        |
| ----------------------- | ----------------------------------------------- |
| Lost update             | One update overwrites another                   |
| Dirty read              | Reads uncommitted data                          |
| Non-repeatable read     | Same row returns a different value              |
| Phantom read            | Same query returns a different set of rows      |
| Read Uncommitted        | Weakest standard isolation level                |
| Read Committed          | Prevents dirty reads                            |
| Repeatable Read         | Prevents dirty and non-repeatable reads         |
| Serializable            | Strongest standard isolation level              |
| Shared lock             | Allows compatible concurrent reads              |
| Exclusive lock          | Controls conflicting access during modification |
| MVCC                    | Maintains multiple row versions                 |
| Pessimistic concurrency | Locks before modification                       |
| Optimistic concurrency  | Detects conflicts and retries                   |
| Deadlock                | Transactions wait on each other's resources     |

## **DBMS: Indexing**

Indexing is one of the most important DBMS concepts for software engineering interviews.

It helps databases retrieve records faster without scanning every row in a table.

Let's understand it from zero.

### **What is an index?**

An index is a data structure that helps a database find records faster.

Think about a textbook.

Suppose you want to find a topic on page 250.

Without an index, you might need to check every page.

With an index, you look up the topic in the index and go directly to the relevant page.

A database index works in a similar way.

Consider an Employees table:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 60000  |
| 102         | Priya | HR          | 45000  |
| 103         | Arjun | Engineering | 55000  |
| 104         | Sneha | Finance     | 65000  |
| 105         | Kiran | HR          | 40000  |
| 106         | Meera | Engineering | 75000  |

Suppose you run:

```
SELECT *
FROM Employees
WHERE employee_id = 105;
```

Without an index, the database might scan the table row by row until it finds employee 105.

This is called a Full Table Scan.

With an index on `employee_id`, the database can search the index and locate the corresponding row more efficiently.

## **How to create an index**

SQL provides the `CREATE INDEX` command.

```
CREATE INDEX idx_employee_id
ON Employees(employee_id);
```

This creates an index on the employee_id column.

Now the database has an additional data structure that helps locate employees by ID.

You can also create an index on a department column:

```
CREATE INDEX idx_department
ON Employees(department);
```

This helps queries that filter by department.

For example:

```
SELECT *
FROM Employees
WHERE department = 'Engineering';
```

Important: Creating an index does not guarantee the database will use it for every query. The query optimizer decides whether the index is useful.

## **How does an index work internally?**

Most relational databases use tree-based structures for common indexes.

One important structure is the B-tree.

### **B-tree**

A B-tree is a self-balancing search tree.

It stores keys in sorted order and supports efficient searching, insertion and deletion.

A simplified example:

**Simplified B-tree illustration**

**50**

**20, 30**

**60, 70**

Conceptual search tree. Actual B-trees support multiple keys and children per node.

Suppose you search for key 60.

1. Start at the root.
2. Compare 60 with 50.
3. Since 60 is greater, move to the right child.
4. Find 60 in that node.

You do not need to scan every key in the table.

### **Why is a B-tree efficient?**

A B-tree keeps its height relatively small by storing multiple keys in each node.

This reduces the number of levels the database must traverse.

For a balanced B-tree, searching takes logarithmic time:

O(log n)

Here, n represents the number of indexed entries.

This is much better than a full scan:

O(n)

For example, with approximately one million entries:

- A full scan might inspect up to one million entries.
- A balanced tree search needs only a small number of tree-level visits.

Actual disk I/O and caching determine real performance.

## **B+ Tree**

B+ trees are especially important in database indexing.

Many relational databases use B+ tree indexes.

A B+ tree differs from a traditional B-tree in how it stores and organizes data.

Key characteristics:

- Internal nodes primarily contain search keys and child pointers.
- Leaf nodes contain indexed keys and references to the corresponding records, or the records themselves depending on the database.
- Leaf nodes are linked, which supports efficient range scans.
- All data entries are found at the leaf level.

**Simplified B+ tree**

**30 | 60**

**10, 20**

**30, 40, 50**

**60, 70, 80**

Leaf nodes are linked from left to right.

Why are linked leaves useful?

Suppose you run:

```
SELECT *
FROM Employees
WHERE employee_id BETWEEN 102 AND 105;
```

The database can locate the starting key and then scan the relevant leaf entries in order.

This makes range queries efficient.

### **B-tree vs B+ tree**

| B-tree                                                           | B+ tree                                    |
| ---------------------------------------------------------------- | ------------------------------------------ |
| Keys and record references can appear in internal and leaf nodes | Record references are stored at leaf level |
| Search can finish at an internal node                            | Search reaches a leaf                      |
| Leaf nodes need not be linked                                    | Leaf nodes are typically linked            |
| Range scanning is less convenient                                | Range scanning is efficient                |

Interview note: Database implementations differ. When discussing database indexes, B+ trees are the key structure to understand.

## **Types of indexes**

Let's study the important index types.

### **Primary index**

A primary index is associated with the table's primary key in traditional indexing terminology.

For example:

```
CREATE TABLE Employees (
    employee_id INT PRIMARY KEY,
    name VARCHAR(100),
    salary DECIMAL(10, 2)
);
```

The primary key is indexed in many relational databases.

However, the exact physical organization depends on the DBMS.

For example:

- InnoDB uses the primary key as its clustered index.
- PostgreSQL creates a unique index for a primary key, but the table itself is not automatically stored in that index order.

### **Unique index**

A unique index prevents duplicate values in the indexed column or combination of columns.

```
CREATE UNIQUE INDEX idx_employee_email
ON Employees(email);
```

This prevents two rows from having the same email address.

NULL handling in unique indexes varies by database.

### **Clustered index**

A clustered index determines how table records are physically organized around the index key.

In databases such as SQL Server and InnoDB, the clustered index's leaf level contains the table rows.

Example:

Suppose employees are organized by employee_id:

| employee_id | name  |
| ----------- | ----- |
| 101         | Ravi  |
| 102         | Priya |
| 103         | Arjun |
| 104         | Sneha |

Searching or scanning in that key order is efficient.

Important: A table generally has only one clustered organization because rows cannot have two different physical orderings at the same time.

### **Non-clustered index**

A non-clustered index is a separate index structure that stores indexed values and references to the corresponding table records.

Example:

```
CREATE INDEX idx_employee_name
ON Employees(name);
```

The index is organized by name, while the table's clustered organization might be based on employee_id.

The database uses the index to locate the required rows.

A table can have multiple non-clustered indexes.

### **Clustered vs non-clustered index**

| Clustered                                                | Non-clustered                                                          |
| -------------------------------------------------------- | ---------------------------------------------------------------------- |
| Determines the table's clustered organization            | Separate index structure                                               |
| Leaf level contains table rows in common implementations | Leaf entries contain keys and row references or primary-key references |
| Usually one clustered index per table                    | Multiple non-clustered indexes are possible                            |
| Useful for scans and lookups in clustered-key order      | Useful for searches on other columns                                   |

Do not assume every DBMS implements clustered indexes identically.

## **Composite index**

A composite index uses multiple columns.

Example:

```
CREATE INDEX idx_department_salary
ON Employees(department, salary);
```

This index contains department first and salary second.

It is useful for queries such as:

```
SELECT *
FROM Employees
WHERE department = 'Engineering';
```

It is also useful for:

```
SELECT *
FROM Employees
WHERE department = 'Engineering'
AND salary > 60000;
```

Why?

The index is ordered by department first, and then by salary within each department.

### **Leftmost prefix rule**

This is a very important interview concept.

For an index on:

```
(department, salary)
```

The index is generally useful for queries that filter using:

- department
- department and salary

It is generally not useful for a query that filters only by salary.

Example:

```
SELECT *
FROM Employees
WHERE salary > 60000;
```

The index starts with department, not salary.

The database might need another access path.

The leftmost-prefix rule is especially relevant to MySQL B-tree composite indexes. Actual optimizer behavior and index features vary by DBMS.

## **Covering index**

A covering index contains all the columns required by a query.

Suppose you run:

```
SELECT name, salary
FROM Employees
WHERE department = 'Engineering';
```

You could create:

```
CREATE INDEX idx_department_name_salary
ON Employees(department, name, salary);
```

The index contains:

- department
- name
- salary

The database might answer the query directly from the index without fetching the full table rows.

This is called an index-only scan or covering-index access, depending on the DBMS.

Advantages:

- Reduces table lookups.
- Improves some read-heavy queries.
- Helps retrieve frequently requested columns.

But wider indexes require more storage and increase write costs.

## **Index selectivity**

Selectivity describes how well a column distinguishes rows.

Consider these columns:

| employee_id | department  |
| ----------- | ----------- |
| 101         | Engineering |
| 102         | HR          |
| 103         | Engineering |
| 104         | Finance     |
| 105         | HR          |

Employee ID has high selectivity because values are unique.

Department has lower selectivity because many employees share the same department.

A high-selectivity column often makes a useful index for equality searches.

However, low-selectivity columns are not automatically bad index candidates. An index might still help with other query patterns, especially when combined with other columns or when only a small portion of rows matches.

## **When should you create an index?**

Indexes are useful for columns frequently used in:

- WHERE conditions.
- JOIN conditions.
- ORDER BY operations.
- GROUP BY operations.
- Range queries.

Example:

```
SELECT *
FROM Employees
WHERE department = 'Engineering'
ORDER BY salary DESC;
```

A composite index might help:

```
CREATE INDEX idx_department_salary
ON Employees(department, salary);
```

The database can potentially use the index to filter by department and retrieve rows in salary order.

The exact benefit depends on the query plan and index ordering.

## **Disadvantages of indexes**

Indexes improve some read operations, but they have costs.

### **Extra storage**

Every index requires additional storage.

A table with many indexes consumes more disk space.

### **Slower INSERT operations**

When a new row is inserted, the database must update the relevant indexes.

### **Slower UPDATE operations**

If an indexed column changes, the database must update the index entries.

### **Slower DELETE operations**

Deleting a row also requires removing its entries from indexes.

### **Index maintenance**

Indexes need maintenance as data changes. Poorly chosen indexes can increase overhead without improving useful queries.

Remember:

An index improves read performance in suitable queries but adds storage and write overhead.

## **Full table scan vs index scan**

| Full table scan                            | Index scan                                |
| ------------------------------------------ | ----------------------------------------- |
| Reads table rows directly                  | Traverses an index                        |
| Often useful for small tables              | Often useful for selective searches       |
| Can be efficient when most rows are needed | Can be efficient when few rows are needed |
| Does not require an index                  | Requires a suitable index                 |

Important interview point:

An index scan is not always faster.

Suppose a query needs 90% of the rows. Reading the whole table sequentially might be cheaper than following index entries and fetching many scattered rows.

The query optimizer chooses the access path based on statistics, estimated costs and other factors.

## **Solved Google interview questions**

**What is an index in DBMS?**

A data structure that helps the database locate records efficiently.

**Why are B+ trees commonly used for database indexes?**

They have high branching factors, small tree heights and linked leaf nodes, which support efficient lookups and range scans.

**What is the difference between a clustered and non-clustered index?**

A clustered index determines the table's clustered organization. A non-clustered index is a separate structure that points to table records.

**Can a table have multiple clustered indexes?**

Generally, no. A table has one clustered organization, but it can have multiple non-clustered indexes.

**What is a composite index?**

An index built using multiple columns.

**What is the leftmost-prefix rule?**

For a composite index, queries using the leading columns can generally benefit from the index. Skipping the leading column often prevents efficient use of the index.

**What is a covering index?**

An index containing all columns required by a query, potentially avoiding additional table lookups.

**Why shouldn't we create indexes on every column?**

Indexes consume storage and slow down INSERT, UPDATE and DELETE operations.

**Does a primary key automatically create an index?**

Most relational databases create a unique index to enforce a primary key, but physical implementation differs.

**Does an index always improve query performance?**

No. It depends on selectivity, table size, query conditions, data distribution and the query execution plan.

## **Practical query analysis**

Suppose you frequently execute:

```
SELECT name, salary
FROM Employees
WHERE department = 'Engineering'
  AND salary > 60000;
```

A suitable composite index might be:

```
CREATE INDEX idx_department_salary
ON Employees(department, salary);
```

To inspect the execution plan, use:

```
EXPLAIN
SELECT name, salary
FROM Employees
WHERE department = 'Engineering'
  AND salary > 60000;
```

`EXPLAIN` helps you understand how the database plans to execute the query.

Look for:

- Full table scan.
- Index scan or index range scan.
- Estimated rows.
- Join strategy.
- Whether an index is being used.

The output format differs between database systems.

## **Final revision**

| Concept             | Remember                                                 |
| ------------------- | -------------------------------------------------------- |
| Index               | Helps locate rows faster                                 |
| Full table scan     | Checks table rows                                        |
| B-tree              | Balanced search tree                                     |
| B+ tree             | Leaf-level entries with linked leaves                    |
| Primary index       | Associated with a primary key in traditional terminology |
| Unique index        | Enforces uniqueness                                      |
| Clustered index     | Defines clustered table organization                     |
| Non-clustered index | Separate index structure                                 |
| Composite index     | Uses multiple columns                                    |
| Covering index      | Contains all columns required by a query                 |
| Selectivity         | How well a column distinguishes rows                     |
| EXPLAIN             | Shows the query execution plan                           |

## **DBMS: Query Execution and Query Optimization**

In the previous lesson, we learned how indexes help databases retrieve data efficiently.

Now let's understand what happens inside a database when you execute a SQL query.

This is called query processing or query execution.

### **How does a database execute a SQL query?**

Consider this query:

```
SELECT name, salary
FROM Employees
WHERE department = 'Engineering'
ORDER BY salary DESC;
```

You write the SQL query, but the database must perform several steps before returning the result.

The main stages are:

- Parsing and validation.
- Query rewriting.
- Query optimization.
- Query execution.
- Returning the result.

### **Parsing and validation**

The database first checks whether your SQL query is valid.

For example:

```
SELECT name, salary
FROM Employees
WHERE department = 'Engineering';
```

The database checks:

- Is the SQL syntax correct?
- Does the Employees table exist?
- Do the name, salary and department columns exist?
- Does the user have permission to access the table?

If the query contains an invalid column:

```
SELECT employee_name
FROM Employees;
```

And `employee_name` does not exist, the database reports an error.

### **Query rewriting**

The database might transform your query into an equivalent form that is easier to optimize.

For example:

```
SELECT *
FROM Employees
WHERE salary > 50000
  AND department = 'Engineering';
```

The optimizer might reorder or simplify conditions where appropriate.

The goal is to preserve the query's meaning while finding a more efficient execution strategy.

### **Query optimization**

This is one of the most important stages.

The database considers different ways to execute the query.

For example, it might choose between:

- Full table scan.
- Index scan.
- Different join algorithms.
- Different join orders.

It estimates the cost of these alternatives and selects a plan.

### **Query execution**

The database executes the selected plan.

It reads the required data, applies filters, performs joins or sorting, and prepares the result.

### **Returning the result**

The database sends the resulting rows to the application.

The application might then display them in a Vue table or another interface.

**SQL query execution flow**

**01**

**Parsing and validation**

Check syntax, tables, columns and permissions

**02**

**Query rewriting**

Transform into an equivalent query form

**03**

**Query optimization**

Choose an efficient execution plan

**04**

**Query execution**

Read, filter, join and sort data

**05**

**Return results**

Send rows to the application

## **What is a query execution plan?**

An execution plan describes how the database intends to execute a SQL query.

Suppose you run:

```
SELECT *
FROM Employees
WHERE employee_id = 105;
```

The database might use:

- A full table scan.
- An index lookup on employee_id.

If a suitable index exists, the optimizer might choose the index.

You can inspect the plan using EXPLAIN.

```
EXPLAIN
SELECT *
FROM Employees
WHERE employee_id = 105;
```

The output depends on the database.

For example, MySQL might show columns such as:

| Column        | Meaning                      |
| ------------- | ---------------------------- |
| type          | Access method                |
| possible_keys | Indexes that might be used   |
| key           | Index selected               |
| rows          | Estimated rows examined      |
| Extra         | Additional execution details |

PostgreSQL uses a different output format.

You can also use:

```
EXPLAIN ANALYZE
SELECT *
FROM Employees
WHERE employee_id = 105;
```

In PostgreSQL, EXPLAIN ANALYZE executes the query and reports actual execution statistics along with the plan.

Use caution with queries that modify data. EXPLAIN ANALYZE executes the statement in PostgreSQL.

## **Full Table Scan vs Index Scan**

Let's compare two approaches.

Suppose the Employees table contains one million rows.

You want:

```
SELECT *
FROM Employees
WHERE employee_id = 500001;
```

### **Full table scan**

The database checks rows in the table until it finds the matching record.

In the worst case, it examines all one million rows.

Time complexity is approximately:

O(n)

### **Index scan**

Suppose employee_id has a B-tree index.

The database searches the index to locate the matching entry.

For a balanced tree, the search takes approximately:

O(log n)

It then fetches the corresponding row if needed.

**Illustrative comparison**

For one million indexed entries, ignoring caching and disk I/O details.

**Full table scan**

Up to 1,000,000 rows

**B-tree search**

About 20 tree levels

A real index lookup also involves page reads and possibly a table-row lookup. The figures illustrate the difference in search work, not measured query time.

Important: The database does not always choose an index.

Suppose you run:

```
SELECT *
FROM Employees;
```

You need every row.

A full table scan is often more efficient than looking up every row through an index.

## **Join algorithms**

When a query joins two tables, the database needs a strategy to combine their rows.

Three important join algorithms are:

- Nested Loop Join.
- Hash Join.
- Sort Merge Join.

These are physical execution strategies. They are different from SQL syntax such as INNER JOIN and LEFT JOIN.

### **Nested Loop Join**

The database takes rows from one table and searches for matching rows in the other table.

Suppose we have:

**Employees**

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 101         | Ravi  | 10            |
| 102         | Priya | 20            |
| 103         | Arjun | 10            |

**Departments**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |

Query:

```
SELECT E.name, D.department_name
FROM Employees E
JOIN Departments D
ON E.department_id = D.department_id;
```

Conceptually:

1. Take Ravi.
2. Find department 10.
3. Take Priya.
4. Find department 20.
5. Take Arjun.
6. Find department 10.

Output:

| name  | department_name |
| ----- | --------------- |
| Ravi  | Engineering     |
| Priya | HR              |
| Arjun | Engineering     |

A simple nested loop without an index has approximate complexity:

O(M * N)

Here M and N are the sizes of the two tables.

An indexed nested loop can be much more efficient because the inner lookup uses an index.

**When is Nested Loop Join useful?**

- When one table is small.
- When the outer table has few rows.
- When the inner table has a suitable index.

### **Hash Join**

A Hash Join builds a hash table from one input and uses it to find matching rows from the other input.

Consider the same Employees and Departments tables.

The database might:

1. Read Departments.
2. Build a hash table using department_id.
3. Read Employees.
4. Look up each employee's department_id in the hash table.
5. Return matching rows.

For example:

```
Hash table:

10 → Engineering
20 → HR
```

Then:

```
Ravi, 10 → Engineering
Priya, 20 → HR
Arjun, 10 → Engineering
```

For a typical in-memory hash join, expected time complexity is approximately:

O(M + N)

**When is Hash Join useful?**

- When joining large tables.
- When equality conditions are used.
- When a suitable index is unavailable.
- When the hash table fits comfortably in memory.

Hash joins usually require additional memory. If the hash table does not fit, the database might use disk-based processing.

### **Sort Merge Join**

A Sort Merge Join sorts both inputs on the join key and then merges the sorted results.

Suppose both tables are sorted by department_id.

**Employees sorted by department_id**

| name  | department_id |
| ----- | ------------- |
| Ravi  | 10            |
| Arjun | 10            |
| Priya | 20            |

**Departments sorted by department_id**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |

The database moves through both sorted inputs and matches equal keys.

If sorting is needed, the typical complexity is:

O(M log M + N log N)

The merge phase itself takes approximately:

O(M + N)

If the inputs are already sorted appropriately, the sorting cost might be avoided.

**When is Sort Merge Join useful?**

- When both inputs are already sorted on the join keys.
- When large datasets are being joined.
- When range-based ordering is useful.
- When the database can benefit from existing ordered indexes.

### **Compare the three join algorithms**

| Algorithm   | Basic approach                        | Often useful when                                     |
| ----------- | ------------------------------------- | ----------------------------------------------------- |
| Nested Loop | Search for matches for each outer row | One input is small or inner index exists              |
| Hash Join   | Build a hash table and probe it       | Large equality joins                                  |
| Sort Merge  | Sort inputs and merge matching keys   | Inputs are sorted or large joins benefit from sorting |

Interview point: There is no universally fastest join algorithm. The optimizer chooses based on table size, indexes, statistics, available memory and data distribution.

## **Cost-Based Query Optimization**

A cost-based optimizer estimates the cost of possible execution plans.

It considers factors such as:

- Number of rows.
- Available indexes.
- Data distribution.
- Estimated disk reads.
- CPU work.
- Memory usage.
- Join order.

Suppose you join three tables:

```
SELECT *
FROM Employees E
JOIN Departments D
ON E.department_id = D.department_id
JOIN Locations L
ON D.location_id = L.location_id;
```

The database has multiple possible join orders.

It might join Employees with Departments first, then join Locations.

Or it might join Departments with Locations first, then join Employees.

The optimizer estimates the cost and selects a plan.

### **Why do statistics matter?**

The database maintains statistics about tables and indexes.

These statistics help estimate:

- How many rows a condition returns.
- How many distinct values a column contains.
- How data is distributed.
- How selective a filter is.

Suppose Engineering has 90% of employees and HR has 10%.

The optimizer needs information about this distribution to estimate query costs.

If statistics are outdated, the optimizer might choose a poor execution plan.

Many databases provide commands to refresh statistics.

For example, PostgreSQL:

```
ANALYZE Employees;
```

MySQL:

```
ANALYZE TABLE Employees;
```

## **Query optimization techniques**

Let's look at practical techniques.

### **Avoid SELECT \***

Instead of:

```
SELECT *
FROM Employees;
```

Prefer:

```
SELECT employee_id, name, salary
FROM Employees;
```

Why?

- Retrieves only required columns.
- Reduces unnecessary data transfer.
- Helps covering-index opportunities.
- Makes the query's requirements clearer.

### **Filter rows early**

Suppose you need Engineering employees earning above ₹60,000.

```
SELECT *
FROM Employees
WHERE department = 'Engineering'
AND salary > 60000;
```

Filtering reduces the rows that later operations need to process.

The optimizer often pushes filters closer to the table scan automatically.

### **Create suitable indexes**

If a query frequently filters by department and salary:

```
CREATE INDEX idx_department_salary
ON Employees(department, salary);
```

A suitable index might reduce the amount of data scanned.

### **Avoid unnecessary functions on indexed columns**

Consider:

```
SELECT *
FROM Employees
WHERE YEAR(joining_date) = 2025;
```

Applying a function to the indexed column might prevent efficient use of a normal index on joining_date.

A range condition is often more index-friendly:

```
SELECT *
FROM Employees
WHERE joining_date >= '2025-01-01'
AND joining_date < '2026-01-01';
```

The optimizer can often use an index on joining_date for this range.

Some databases support function-based or expression indexes, which provide another option.

### **Avoid unnecessary DISTINCT**

```
SELECT DISTINCT department
FROM Employees;
```

DISTINCT removes duplicate values.

But duplicate elimination requires additional work, often involving sorting or hashing.

If you do not need unique values, avoid adding DISTINCT unnecessarily.

### **Use pagination**

Instead of retrieving thousands of rows at once:

```
SELECT *
FROM Employees;
```

Retrieve a limited number:

```
SELECT *
FROM Employees
ORDER BY employee_id
LIMIT 20 OFFSET 0;
```

For the next page:

```
SELECT *
FROM Employees
ORDER BY employee_id
LIMIT 20 OFFSET 20;
```

For large offsets, this approach becomes expensive because the database might still need to process many skipped rows.

Keyset pagination is often more efficient.

Example:

```
SELECT *
FROM Employees
WHERE employee_id > 120
ORDER BY employee_id
LIMIT 20;
```

This retrieves the next page after employee 120, assuming employee_id is unique and ordered.

## **N+1 Query Problem**

This is especially important for frontend developers and backend interviews.

The N+1 query problem happens when an application executes one query to retrieve a list, followed by one additional query for every item in that list.

Suppose your application displays 100 employees and their department names.

A poor approach:

```
SELECT *
FROM Employees;
```

This retrieves 100 employees.

Then the application executes another query for each employee:

```
SELECT department_name
FROM Departments
WHERE department_id = 10;
```

If there are 100 employees, the application executes:

- 1 query to retrieve employees.
- 100 queries to retrieve department information.

Total:

1 + 100 = 101 queries

This is the N+1 problem.

### **Better approach: JOIN**

```
SELECT
    E.employee_id,
    E.name,
    D.department_name
FROM Employees E
JOIN Departments D
ON E.department_id = D.department_id;
```

Now the application retrieves the required data using one query.

**N+1 comparison**

**N+1 approach**

# **101**

Queries for 100 employees

**JOIN approach**

# **1**

Query for the combined result

The JOIN approach reduces repeated database round trips.

The N+1 problem also occurs in ORM frameworks when related records are loaded lazily inside loops.

## **Solved Google interview questions**

**What is query optimization?**

Query optimization is the process of selecting an efficient execution plan for a SQL query.

**What is an execution plan?**

It describes the operations the database intends to perform to execute a query.

**What is a cost-based optimizer?**

An optimizer that estimates the cost of alternative execution plans and chooses a plan based on those estimates.

**Why might a database choose a full table scan instead of an index?**

A full scan might be cheaper when the query needs a large portion of the table or the table is small.

**What is a Hash Join?**

A join algorithm that builds a hash table from one input and uses it to find matching rows from another input.

**When is Nested Loop Join useful?**

When one input is small or the inner table has an efficient index.

**What is a Sort Merge Join?**

A join algorithm that sorts both inputs by their join keys and merges matching rows.

**What is the N+1 query problem?**

An application executes one query to retrieve a collection and then an additional query for every item in that collection.

**How do you investigate a slow SQL query?**

1. Inspect its execution plan using EXPLAIN.
2. Check whether it scans the entire table.
3. Check available and selected indexes.
4. Review joins and filters.
5. Check table statistics and estimated versus actual row counts.
6. Measure performance after making changes.

## **Practical interview example**

Suppose this query is slow:

```
SELECT *
FROM Employees
WHERE department = 'Engineering'
AND YEAR(joining_date) = 2025
ORDER BY salary DESC;
```

A possible improvement:

```
SELECT employee_id, name, salary
FROM Employees
WHERE department = 'Engineering'
AND joining_date >= '2025-01-01'
AND joining_date < '2026-01-01'
ORDER BY salary DESC;
```

Potential supporting index:

```
CREATE INDEX idx_department_joining_date
ON Employees(department, joining_date);
```

Why is this better?

- It retrieves only the required columns.
- It uses a date range instead of applying YEAR() to every candidate row.
- It provides an index that starts with department and then joining_date.
- It reduces unnecessary data processing.

The index might not eliminate the sorting step because the query sorts by salary, not by joining_date. The actual plan will tell you whether another index design is worthwhile.

Never assume a query is faster simply because it looks shorter. Measure it using the execution plan and actual runtime.

## **Final revision**

| Concept              | Remember                                       |
| -------------------- | ---------------------------------------------- |
| Query processing     | Parsing, rewriting, optimization and execution |
| Execution plan       | Describes how the query runs                   |
| EXPLAIN              | Inspects the execution plan                    |
| Full table scan      | Reads the table rows                           |
| Index scan           | Uses an index to locate rows                   |
| Nested Loop Join     | Searches for matches row by row                |
| Hash Join            | Uses a hash table to match rows                |
| Sort Merge Join      | Sorts and merges matching keys                 |
| Cost-based optimizer | Chooses a plan using estimated costs           |
| Statistics           | Help estimate query costs                      |
| N+1 problem          | One collection query plus one query per item   |
| Keyset pagination    | Uses the last-seen key to fetch the next page  |

## **DBMS: Database Recovery and Deadlocks**

In the previous lesson, we covered query execution and optimization.

Now we'll study two important DBMS topics:

- Database recovery, how a database restores data after a failure.
- Database deadlocks, how transactions get stuck waiting for one another.

These topics are closely connected to transaction management and ACID properties.

## **Database Recovery**

### **What is database recovery?**

Database recovery is the process of restoring a database to a consistent state after a failure.

Failures include:

- Power failure.
- Operating system crash.
- Database server crash.
- Hardware failure.
- Transaction failure.
- Accidental data modification.

Consider a bank transfer.

Account A has ₹10,000.

Account B has ₹5,000.

You transfer ₹2,000 from A to B.

The transaction performs two operations:

```
UPDATE Accounts
SET balance = balance - 2000
WHERE account_id = 'A';

UPDATE Accounts
SET balance = balance + 2000
WHERE account_id = 'B';
```

Expected balances:

| Account | Before  | After  |
| ------- | ------- | ------ |
| A       | ₹10,000 | ₹8,000 |
| B       | ₹5,000  | ₹7,000 |

But suppose the database crashes after deducting ₹2,000 from A and before adding it to B.

Without recovery, the database might contain:

| Account | Balance |
| ------- | ------- |
| A       | ₹8,000  |
| B       | ₹5,000  |

The database has lost ₹2,000 from the combined account balance.

Recovery mechanisms help prevent this inconsistent state from becoming permanent.

## **Transaction Logs**

### **What is a transaction log?**

A transaction log is a record of database changes and transaction events.

The database uses it to recover data after failures.

For example, a simplified log might look like this:

| Log record | Operation                                 |
| ---------- | ----------------------------------------- |
| L1         | Transaction T1 started                    |
| L2         | T1 changed Account A from 10,000 to 8,000 |
| L3         | T1 changed Account B from 5,000 to 7,000  |
| L4         | T1 committed                              |

The database records enough information to determine which transactions completed and which did not.

A log record often contains information such as:

- Transaction identifier.
- Data item or page identifier.
- Previous value.
- New value.
- Log sequence number.
- Commit information.

Actual log formats vary by database system.

### **Why do we need logs?**

Suppose a crash happens after L2 but before L3.

The log tells the recovery system:

- T1 started.
- Account A was modified.
- T1 did not commit.

The recovery system identifies T1 as an incomplete transaction and reverses its effects when required.

This is called UNDO.

Now suppose the crash happens after L4, but the updated data pages have not yet been written to the database's main data files.

The log shows that T1 committed.

The recovery system reapplies the committed changes when required.

This is called REDO.

## **UNDO and REDO**

These are fundamental recovery operations.

### **UNDO**

UNDO reverses changes made by an incomplete or aborted transaction.

Example:

Before transaction:

```
Account A = ₹10,000
```

Transaction changes it:

```
Account A = ₹8,000
```

But the transaction fails before COMMIT.

UNDO restores:

```
Account A = ₹10,000
```

### **REDO**

REDO reapplies changes made by a committed transaction when those changes are missing from the database's data files.

Example:

Transaction commits:

```
Account A = ₹8,000
```

But a crash occurs before the modified data page is written to disk.

REDO reapplies the committed change:

```
Account A = ₹8,000
```

### **UNDO vs REDO**

| UNDO                                        | REDO                              |
| ------------------------------------------- | --------------------------------- |
| Reverses changes                            | Reapplies changes                 |
| Used for incomplete or aborted transactions | Used to restore committed changes |
| Restores previous values                    | Applies new values                |

Memory tip:

- UNDO means go back.
- REDO means apply again.

## **Write-Ahead Logging (WAL)**

### **What is WAL?**

WAL stands for Write-Ahead Logging.

It follows an important rule:

The database must write the relevant log record to stable storage before writing the corresponding modified data page to the database's data files.

Why?

Suppose the database updates an account balance.

The modified data page is still in memory.

Before writing that page to the main database files, the corresponding log record must be safely written.

If the server crashes, the database uses the log to recover.

**Simplified WAL sequence**

1. **Transaction changes data**

   Account A changes from ₹10,000 to ₹8,000 in memory.
2. **Write log record**

   Record the old and new values in the transaction log.
3. **Flush required log records**

   Ensure the log is safely stored before the corresponding data page is written.
4. **Write data page**

   The modified page is written to the database files later.

Important: WAL does not mean every modified data page must be written immediately. The log and data pages have different write schedules.

### **Why is WAL important?**

- Supports crash recovery.
- Helps maintain atomicity.
- Supports durability.
- Allows the database to recover committed changes.
- Helps reverse incomplete transactions.

PostgreSQL uses WAL. Other database systems have their own logging and recovery implementations.

## **Checkpoints**

### **What is a checkpoint?**

A checkpoint is a recovery mechanism that records a known recovery position and helps limit how much historical log information the database needs to process during recovery.

Consider this simplified timeline:

```
Transaction T1 starts
       |
       v
Database changes occur
       |
       v
Transaction T1 commits
       |
       v
Checkpoint
       |
       v
More transactions occur
       |
       v
Database crash
```

During recovery, the database uses checkpoint information to determine where recovery processing needs to begin.

Without checkpoints, the database might need to examine a much larger portion of its transaction log.

Important: A checkpoint does not necessarily mean every active transaction has finished or every dirty page has been written. Exact checkpoint behavior differs across DBMSs.

### **Why do databases use checkpoints?**

- Reduce recovery time.
- Limit the amount of log processing.
- Help manage dirty pages.
- Establish recovery positions.

## **Crash Recovery Example**

Suppose the log contains:

| Log record | Transaction    |
| ---------- | -------------- |
| L1         | T1 started     |
| L2         | T1 updated A   |
| L3         | T1 committed   |
| L4         | T2 started     |
| L5         | T2 updated B   |
| L6         | T3 started     |
| L7         | T3 updated C   |
| L8         | T3 committed   |
| L9         | Database crash |

At the time of the crash:

- T1 committed.
- T2 did not commit.
- T3 committed.

The simplified recovery actions are:

| Transaction | Status     | Recovery action                 |
| ----------- | ---------- | ------------------------------- |
| T1          | Committed  | REDO if its changes are missing |
| T2          | Incomplete | UNDO its changes                |
| T3          | Committed  | REDO if its changes are missing |

The exact recovery algorithm depends on the database's logging and checkpoint implementation.

The important interview principle is:

Committed transactions must survive recovery. Incomplete transactions must not leave partial effects.

## **Database Deadlocks**

### **What is a deadlock?**

A deadlock happens when two or more transactions wait indefinitely for resources held by one another.

Let's understand this with a simple example.

There are two database rows:

- Row A.
- Row B.

Two transactions operate on them.

Transaction T1:

```
BEGIN;

UPDATE Accounts
SET balance = balance - 100
WHERE account_id = 'A';

UPDATE Accounts
SET balance = balance + 100
WHERE account_id = 'B';
```

Transaction T2:

```
BEGIN;

UPDATE Accounts
SET balance = balance - 200
WHERE account_id = 'B';

UPDATE Accounts
SET balance = balance + 200
WHERE account_id = 'A';
```

Suppose the following happens:

1. T1 locks Row A.
2. T2 locks Row B.
3. T1 requests Row B, but T2 holds it.
4. T2 requests Row A, but T1 holds it.

Now both transactions are waiting.

Neither transaction proceeds.

**Deadlock situation**

**Transaction T1**

Holds Row A

Waiting for Row B

**Transaction T2**

Holds Row B

Waiting for Row A

**Both transactions are stuck.**

The database needs a mechanism to detect and resolve this situation.

## **Four Necessary Conditions for Deadlock**

A deadlock requires four conditions, traditionally called the Coffman conditions.

All four must be present.

### **Mutual Exclusion**

A resource is held by one transaction at a time when the resource requires exclusive access.

Example: T1 holds an exclusive lock on Row A.

T2 cannot acquire another conflicting exclusive lock on Row A.

### **Hold and Wait**

A transaction holds one resource while waiting for another.

Example:

- T1 holds Row A.
- T1 waits for Row B.

### **No Preemption**

A resource cannot simply be taken away from a transaction. The transaction must release it, usually by committing or rolling back.

### **Circular Wait**

Transactions form a circular chain of waiting.

Example:

```
T1 waits for T2
T2 waits for T1
```

For a longer cycle:

```
T1 → T2 → T3 → T1
```

### **Remember the four conditions**

| Condition        | Meaning                                        |
| ---------------- | ---------------------------------------------- |
| Mutual Exclusion | Resource cannot be shared in a conflicting way |
| Hold and Wait    | Holds one resource while waiting for another   |
| No Preemption    | Resource cannot be forcibly taken away         |
| Circular Wait    | Waiting forms a cycle                          |

Interview question:

What are the four necessary conditions for deadlock?

Answer: Mutual exclusion, hold and wait, no preemption and circular wait.

## **Wait-for Graph**

### **What is a wait-for graph?**

A wait-for graph represents which transactions are waiting for other transactions.

Each transaction is represented by a node.

An arrow from T1 to T2 means:

T1 is waiting for a resource currently held by T2.

Consider:

- T1 holds Row A and waits for Row B.
- T2 holds Row B and waits for Row A.

The graph is:

```
T1 ─────→ T2
↑         |
|         |
└─────────┘
```

There is a cycle.

A cycle in a wait-for graph indicates deadlock in the usual single-instance resource model used for database lock deadlock detection.

For example:

```
T1 → T2 → T3 → T1
```

This also indicates a deadlock cycle.

### **Interview question**

How does a database detect deadlocks?

Answer:

A database can construct or maintain a wait-for graph. It looks for cycles. When it finds a deadlock, it chooses a transaction to abort or roll back so the remaining transactions proceed.

Some database systems use different internal detection algorithms, but cycle detection is a fundamental concept.

## **Deadlock Prevention**

Deadlock prevention means designing the system so at least one of the four necessary deadlock conditions cannot occur.

### **Prevent Circular Wait**

Assign a fixed order to resources.

For example:

```
Always lock Row A before Row B.
```

Both T1 and T2 must acquire locks in the same order.

This prevents the circular waiting pattern in our example.

### **Prevent Hold and Wait**

Require a transaction to acquire all required resources before it starts processing.

This is not always practical because the transaction might not know all required resources in advance.

### **Allow Preemption**

The system might abort a transaction and release its locks when necessary.

Database deadlock resolution commonly uses transaction rollback rather than physically taking a lock away while the transaction continues.

### **Reduce Mutual Exclusion**

Use shared locks or other concurrency techniques when operations do not require exclusive access.

However, exclusive access is still necessary for many modifications.

## **Deadlock Detection and Recovery**

Most relational databases detect deadlocks and automatically select a transaction as a victim.

Example:

```
T1 holds Row A
T2 holds Row B

T1 waits for Row B
T2 waits for Row A
```

The database detects the cycle.

It chooses T2 as the victim.

Then:

1. T2 is rolled back.
2. T2's locks are released.
3. T1 acquires Row B.
4. T1 completes.

The application receives an error for the aborted transaction.

The application should handle the error and retry the transaction when appropriate.

Important: The database does not guarantee that the same transaction will always be selected as the victim. Selection policies vary.

## **Deadlock vs Starvation**

These concepts are related but different.

| Deadlock                                     | Starvation                                             |
| -------------------------------------------- | ------------------------------------------------------ |
| Transactions wait for one another in a cycle | A transaction repeatedly fails to get resources        |
| No transaction in the cycle progresses       | Other transactions continue progressing                |
| Usually resolved by aborting a transaction   | Addressed through fair scheduling or priority policies |

Example of starvation:

A low-priority transaction repeatedly waits because higher-priority transactions keep acquiring the resource first.

The system continues working, but the low-priority transaction makes no progress.

## **Practical Example: Preventing Deadlocks in Applications**

Suppose two application requests update the same two account records.

One request locks Account A and then Account B.

Another locks Account B and then Account A.

This creates a deadlock risk.

A practical solution is to acquire locks in a consistent order.

For example, always lock accounts in ascending account ID order.

```
Account A → Account B
```

Both transactions follow the same sequence.

This reduces circular wait.

Other practical precautions:

- Keep transactions short.
- Avoid unnecessary locks.
- Access shared resources in a consistent order.
- Add appropriate indexes so updates locate rows efficiently.
- Handle deadlock errors with controlled retries.
- Avoid waiting for external services while holding database locks.

An important point: Indexes help reduce the amount of work needed to locate rows, but they do not eliminate every deadlock.

## **Solved interview questions**

**What is database recovery?**

Database recovery restores the database to a consistent state after a failure.

**What is a transaction log?**

A record of transaction operations and database changes used for recovery.

**What is Write-Ahead Logging?**

WAL requires the relevant log record to reach stable storage before the corresponding modified data page is written to the database files.

**What is a checkpoint?**

A recovery mechanism that records a known recovery position and helps reduce recovery work.

**What is the difference between UNDO and REDO?**

UNDO reverses incomplete changes. REDO reapplies committed changes when needed.

**Why do databases need both UNDO and REDO?**

To prevent incomplete transactions from leaving partial effects and to preserve committed changes after a crash.

**What is a deadlock?**

A situation where transactions wait for resources held by one another, creating a cycle that prevents progress.

**What are the four necessary conditions for deadlock?**

Mutual exclusion, hold and wait, no preemption and circular wait.

**What is a wait-for graph?**

A directed graph showing which transactions are waiting for other transactions. A cycle indicates deadlock under the usual database lock model.

**How do databases recover from deadlocks?**

They detect the deadlock, choose a victim transaction, roll it back and release its locks.

**How do you reduce deadlocks?**

Use consistent lock ordering, keep transactions short, avoid unnecessary locks and retry aborted transactions safely.

## **Quick revision**

| Term               | Key point                                                 |
| ------------------ | --------------------------------------------------------- |
| Recovery           | Restore database consistency after failure                |
| Transaction log    | Records changes and transaction events                    |
| UNDO               | Reverse incomplete changes                                |
| REDO               | Reapply committed changes when needed                     |
| WAL                | Log must be safely written before corresponding data page |
| Checkpoint         | Helps limit recovery work                                 |
| Deadlock           | Transactions wait in a cycle                              |
| Coffman conditions | Four necessary conditions for deadlock                    |
| Wait-for graph     | Represents transaction waiting relationships              |
| Deadlock recovery  | Abort a victim and release its locks                      |
| Starvation         | A transaction repeatedly fails to get resources           |

## **DBMS: Views, Materialized Views, Stored Procedures, Functions and Triggers**

These database objects help developers organize SQL logic, control data access and automate database operations.

We'll learn each one from the basics.

## **Views**

### **What is a view?**

A view is a virtual table created from the result of a SQL query.

It usually does not store the actual result rows. Instead, the database stores the query definition and runs it when you access the view.

Suppose your Employees table contains:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 70000  |
| 102         | Priya | HR          | 55000  |
| 103         | Arjun | Engineering | 80000  |
| 104         | Sneha | Sales       | 60000  |

You often need only employee names and departments.

Instead of writing the same query repeatedly, create a view.

```
CREATE VIEW EmployeeDetails AS
SELECT employee_id, name, department
FROM Employees;
```

Now use it like a table:

```
SELECT *
FROM EmployeeDetails;
```

Output:

| employee_id | name  | department  |
| ----------- | ----- | ----------- |
| 101         | Ravi  | Engineering |
| 102         | Priya | HR          |
| 103         | Arjun | Engineering |
| 104         | Sneha | Sales       |

The view hides the salary column.

### **Why do we use views?**

- Simplify complex queries.
- Hide sensitive columns.
- Provide controlled access to data.
- Reuse commonly needed queries.
- Present data in a convenient format.

### **Views for data security**

Suppose HR employees need employee names and departments but should not see salaries.

Create:

```
CREATE VIEW PublicEmployeeDetails AS
SELECT employee_id, name, department
FROM Employees;
```

Grant access to the view instead of granting unrestricted access to the underlying table.

The exact permission commands depend on the DBMS.

Important: A view is not automatically a security boundary. You must configure permissions correctly and consider the database's view security rules.

### **Can we modify data through a view?**

Some views are updatable.

For example:

```
CREATE VIEW EngineeringEmployees AS
SELECT employee_id, name, department
FROM Employees
WHERE department = 'Engineering';
```

You might be able to insert, update or delete rows through this view.

Example:

```
UPDATE EngineeringEmployees
SET name = 'Ravi Kumar'
WHERE employee_id = 101;
```

This updates the underlying Employees table if the view is updatable.

However, views involving joins, grouping, aggregation, DISTINCT or complex expressions often have restrictions. Rules vary by DBMS.

### **How do we modify or delete a view?**

Modify the view definition:

```
CREATE OR REPLACE VIEW EmployeeDetails AS
SELECT employee_id, name, department, salary
FROM Employees;
```

This syntax is supported by PostgreSQL and several other databases. MySQL also supports `CREATE OR REPLACE VIEW`.

Delete the view:

```
DROP VIEW EmployeeDetails;
```

Dropping a view does not delete the underlying Employees table.

## **Materialized Views**

### **What is a materialized view?**

A materialized view stores the result of a query physically.

Unlike a regular view, it does not need to calculate the complete result from scratch every time you access it.

Suppose your company has millions of sales records.

You frequently need total sales by department.

```
SELECT department, SUM(amount) AS total_sales
FROM Sales
GROUP BY department;
```

Running this query repeatedly might be expensive.

A materialized view stores the result.

```
CREATE MATERIALIZED VIEW DepartmentSales AS
SELECT department, SUM(amount) AS total_sales
FROM Sales
GROUP BY department;
```

Now:

```
SELECT *
FROM DepartmentSales;
```

The database reads the stored result.

### **Regular view vs Materialized view**

| Regular View                                  | Materialized View                     |
| --------------------------------------------- | ------------------------------------- |
| Usually stores the query definition           | Stores query results                  |
| Calculates results when accessed              | Reads stored results                  |
| Reflects current underlying data when queried | Might contain stale data              |
| Usually requires less storage                 | Requires additional storage           |
| Useful for simplifying queries                | Useful for expensive repeated queries |

### **What happens when the original table changes?**

Suppose the Sales table receives a new record.

The regular view reflects the updated data when queried.

The materialized view might still contain the previous result until it is refreshed.

In PostgreSQL:

```
REFRESH MATERIALIZED VIEW DepartmentSales;
```

This refreshes the stored result.

Some databases support automatic or incremental refresh mechanisms. Others have different syntax and capabilities.

### **When should you use a materialized view?**

- Large reporting queries.
- Dashboard summaries.
- Expensive aggregations.
- Repeated analytical queries.
- Data that does not need immediate freshness.

Example:

A dashboard displays total monthly revenue. Instead of recalculating millions of sales records every time, the application reads a refreshed materialized view.

## **Stored Procedures**

### **What is a stored procedure?**

A stored procedure is a named collection of SQL statements stored in the database.

You execute it when you need that database logic.

Suppose your application frequently transfers money between two accounts.

You might define the transfer logic inside a stored procedure.

A simplified MySQL example:

```
DELIMITER //

CREATE PROCEDURE TransferMoney(
    IN from_account INT,
    IN to_account INT,
    IN transfer_amount DECIMAL(10,2)
)
BEGIN
    START TRANSACTION;

    UPDATE Accounts
    SET balance = balance - transfer_amount
    WHERE account_id = from_account;

    UPDATE Accounts
    SET balance = balance + transfer_amount
    WHERE account_id = to_account;

    COMMIT;
END //

DELIMITER ;
```

Execute it:

```
CALL TransferMoney(101, 102, 2000);
```

The procedure performs the transfer operations.

This is a simplified illustration. A production procedure should validate the amount, check account existence and available balance, handle errors, and roll back on failure.

### **Types of parameters**

Stored procedures often support three parameter modes.

| Parameter | Meaning                                     |
| --------- | ------------------------------------------- |
| IN        | Pass a value into the procedure             |
| OUT       | Return a value through a parameter          |
| INOUT     | Pass a value in and return a modified value |

For example, a MySQL procedure with an OUT parameter:

```
DELIMITER //

CREATE PROCEDURE GetEmployeeCount(
    OUT total INT
)
BEGIN
    SELECT COUNT(*)
    INTO total
    FROM Employees;
END //

DELIMITER ;
```

Call it:

```
CALL GetEmployeeCount(@count);

SELECT @count;
```

The output variable contains the employee count.

### **Why use stored procedures?**

- Reuse database logic.
- Centralize business operations.
- Reduce repeated SQL code.
- Control access to database operations.
- Reduce application-to-database round trips in suitable cases.

### **Disadvantages**

- Business logic becomes tied to the database.
- Debugging and testing might be more difficult.
- Procedures use database-specific languages and syntax.
- Large amounts of application logic inside procedures can make maintenance harder.

## **Functions**

### **What is a database function?**

A database function is a reusable routine that returns a value.

For example, you might create a function that calculates an annual salary from a monthly salary.

PostgreSQL example:

```
CREATE FUNCTION AnnualSalary(monthly_salary NUMERIC)
RETURNS NUMERIC
LANGUAGE SQL
AS $$
    SELECT monthly_salary * 12;
$$;
```

Use it:

```
SELECT
    name,
    AnnualSalary(salary) AS annual_salary
FROM Employees;
```

If Ravi earns ₹70,000 per month, the function returns ₹8,40,000.

### **Types of functions**

Two broad categories are:

- Built-in functions.
- User-defined functions.

Built-in examples:

```
SELECT UPPER('ravi');
SELECT LOWER('ENGINEERING');
SELECT LENGTH('Google');
SELECT CURRENT_DATE;
```

User-defined functions are created by developers for specific operations.

### **Function vs Stored Procedure**

| Function                                         | Stored Procedure                                 |
| ------------------------------------------------ | ------------------------------------------------ |
| Designed to return a value or table              | Designed to perform a database operation         |
| Often called inside SQL expressions              | Usually invoked using a procedure-call statement |
| Useful for calculations and reusable expressions | Useful for multi-step database operations        |
| Restrictions on side effects vary by DBMS        | Often supports more procedural operations        |

These are general differences, not universal rules. PostgreSQL functions can return tables, and database-specific function capabilities vary.

## **Triggers**

### **What is a trigger?**

A trigger is a database operation that executes automatically when a specified event occurs.

You do not call a trigger directly like a stored procedure.

The database fires it when the configured event happens.

Common trigger events:

- INSERT.
- UPDATE.
- DELETE.

Suppose your company needs to maintain an audit record whenever an employee's salary changes.

You have two tables.

**Employees**

| employee_id | name | salary |
| ----------- | ---- | ------ |
| 101         | Ravi | 70000  |

**SalaryAudit**

| employee_id | old_salary | new_salary |
| ----------- | ---------- | ---------- |
|             |            |            |

When Ravi's salary changes, the trigger records the previous and new salaries.

PostgreSQL example:

First, create the audit table:

```
CREATE TABLE SalaryAudit (
    audit_id SERIAL PRIMARY KEY,
    employee_id INT,
    old_salary NUMERIC,
    new_salary NUMERIC,
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

Create a trigger function:

```
CREATE FUNCTION LogSalaryChange()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO SalaryAudit (
        employee_id,
        old_salary,
        new_salary
    )
    VALUES (
        OLD.employee_id,
        OLD.salary,
        NEW.salary
    );

    RETURN NEW;
END;
$$;
```

Create the trigger:

```
CREATE TRIGGER salary_update_trigger
AFTER UPDATE OF salary ON Employees
FOR EACH ROW
WHEN (OLD.salary IS DISTINCT FROM NEW.salary)
EXECUTE FUNCTION LogSalaryChange();
```

Now update Ravi's salary:

```
UPDATE Employees
SET salary = 80000
WHERE employee_id = 101;
```

The database automatically fires the trigger.

The audit table receives:

| employee_id | old_salary | new_salary |
| ----------- | ---------- | ---------- |
| 101         | 70000      | 80000      |

Here:

- `OLD` represents the row before the change.
- `NEW` represents the row after the change.
- `AFTER UPDATE` means the trigger executes after the update operation.
- `FOR EACH ROW` means it executes once for each affected row.

PostgreSQL supports `OLD` and `NEW` in row-level triggers. Other DBMSs have their own syntax and trigger behavior.

### **BEFORE vs AFTER triggers**

| BEFORE Trigger                                   | AFTER Trigger                          |
| ------------------------------------------------ | -------------------------------------- |
| Executes before the database operation completes | Executes after the operation           |
| Useful for validating or modifying incoming data | Useful for auditing or related actions |
| Can modify the incoming row in supported DBMSs   | Usually observes the completed change  |

### **Row-level vs Statement-level triggers**

**Row-level trigger**

Executes once for every affected row.

If an UPDATE changes 100 rows, a row-level trigger fires 100 times.

**Statement-level trigger**

Executes once for the entire SQL statement, regardless of how many rows it changes.

Support and syntax vary by database. PostgreSQL supports both.

### **Why use triggers?**

- Audit logging.
- Automatic tracking of changes.
- Enforcing certain data rules.
- Maintaining related database information.
- Recording specific database events.

### **Disadvantages of triggers**

- They execute automatically, which can make behavior harder to trace.
- They add work to INSERT, UPDATE or DELETE operations.
- They can create unexpected side effects.
- Poorly designed triggers can cause recursion or complex dependencies.
- They can make debugging difficult.

Use triggers when automatic database-level behavior is appropriate. Avoid hiding large amounts of business logic inside them.

## **Compare all five database objects**

| Feature           | Main purpose                                | How it runs                                |
| ----------------- | ------------------------------------------- | ------------------------------------------ |
| View              | Present data as a virtual table             | Queried like a table                       |
| Materialized View | Store query results                         | Queried like a table, refreshed separately |
| Stored Procedure  | Execute a collection of database operations | Called explicitly                          |
| Function          | Return a reusable result                    | Called in an expression or SQL statement   |
| Trigger           | Automatically react to database events      | Fired by an event                          |

## **Practical scenario**

Suppose you are developing an Employee Management System.

Here is where each object fits:

| Requirement                                                                   | Suitable object   |
| ----------------------------------------------------------------------------- | ----------------- |
| Show employees without exposing salary                                        | View              |
| Display precomputed department salary totals                                  | Materialized View |
| Transfer an employee between departments through multiple database operations | Stored Procedure  |
| Calculate annual salary                                                       | Function          |
| Record every salary modification                                              | Trigger           |

## **Solved Google interview questions**

**What is a view?**

A view is a virtual table based on a stored SQL query.

**Does a regular view store data?**

Usually, no. It stores the query definition and calculates results when accessed.

**What is a materialized view?**

A materialized view physically stores the result of a query.

**What is the main difference between a view and a materialized view?**

A regular view generally calculates its result when queried. A materialized view reads stored results that need refreshing.

**What is a stored procedure?**

A named collection of SQL statements stored in the database and executed when called.

**What is a database function?**

A reusable database routine designed to return a value or result.

**What is a trigger?**

A database routine that executes automatically when a configured database event occurs.

**What is the difference between OLD and NEW in triggers?**

OLD represents the previous row values. NEW represents the incoming or updated row values, where supported.

**Can a trigger be called directly?**

Usually, no. The database fires it automatically when its configured event occurs.

**Can a view be updated?**

Some simple views are updatable. Views involving complex joins, grouping or aggregation often have restrictions.

**Why use materialized views for dashboards?**

They store expensive query results so repeated dashboard requests do not need to recalculate everything.

## **Quick revision**

- View: virtual table based on a query.
- Materialized View: physically stored query result.
- Stored Procedure: reusable database operation.
- Function: reusable routine that returns a result.
- Trigger: automatic response to a database event.
- OLD: previous row values.
- NEW: incoming or updated row values.
- Refresh: update a materialized view's stored result.

## **DBMS: NoSQL Databases**

So far, we've focused mainly on relational databases such as MySQL and PostgreSQL.

Now let's understand NoSQL databases, why they exist, how they work and when companies use them.

## **What is NoSQL?**

NoSQL stands for "Not Only SQL".

It refers to a category of databases that use data models other than the traditional relational table model, or provide different approaches to storing and accessing data.

Popular examples include:

- MongoDB
- Redis
- Apache Cassandra
- Amazon DynamoDB
- Neo4j

Traditional relational databases organize data into tables with rows and columns.

Many NoSQL databases use models such as:

- Document.
- Key-value.
- Column-family.
- Graph.

## **SQL vs NoSQL**

Consider an Employee Management System.

In a relational database, you might store employees in one table and departments in another.

**Employees**

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 101         | Ravi  | 10            |
| 102         | Priya | 20            |

**Departments**

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |

The relationship connects employees to departments.

In a document database, you might store an employee as a document:

```
{
  "employee_id": 101,
  "name": "Ravi",
  "department": {
    "department_id": 10,
    "department_name": "Engineering"
  },
  "skills": ["JavaScript", "Vue", "TypeScript"]
}
```

The employee's department and skills are stored inside the same document.

**Relational vs Document model**

**Relational model**

**Employees**

employee_id | name | department_id

101 | Ravi | 10

**Departments**

department_id | name

10 | Engineering

Related through a department ID.

**Document model**

Employee document

Employee + department + skills in one document

101

Ravi

Engineering

Neither model is automatically better. The right choice depends on your data, access patterns, consistency requirements and application needs.

## **Types of NoSQL databases**

There are four major categories.

## **Document Databases**

### **What is a document database?**

A document database stores data as documents, often in JSON-like formats.

A document contains fields and values. Different documents in the same collection do not always need identical fields.

MongoDB is a popular document database.

### **MongoDB example**

Imagine an Employees collection.

One document:

```
{
  "_id": 101,
  "name": "Ravi",
  "age": 27,
  "department": "Engineering",
  "skills": ["Vue", "JavaScript", "TypeScript"]
}
```

Another document:

```
{
  "_id": 102,
  "name": "Priya",
  "department": "HR",
  "location": "Hyderabad"
}
```

Notice:

- Ravi has an age and skills field.
- Priya has a location field.
- The documents have different fields.

This flexibility is called schema flexibility.

It does not mean MongoDB has no schema. You can enforce validation rules when needed.

### **Basic MongoDB operations**

In MongoDB, a database contains collections, and collections contain documents.

The relational comparison is:

| Relational database | MongoDB    |
| ------------------- | ---------- |
| Database            | Database   |
| Table               | Collection |
| Row                 | Document   |
| Column              | Field      |
| Primary key         | `_id`      |

Insert a document:

```
db.employees.insertOne({
  name: "Ravi",
  department: "Engineering",
  salary: 70000
});
```

Find employees:

```
db.employees.find();
```

Find Engineering employees:

```
db.employees.find({
  department: "Engineering"
});
```

Update an employee:

```
db.employees.updateOne(
  { name: "Ravi" },
  { $set: { salary: 80000 } }
);
```

Delete an employee:

```
db.employees.deleteOne({
  name: "Ravi"
});
```

These are MongoDB commands, not standard SQL.

### **When should you use a document database?**

- Product catalogs with different product attributes.
- Content management systems.
- User profiles.
- Applications with nested data.
- Data structures that change frequently.

Example:

An online store sells laptops, shoes and furniture.

Each product has different attributes.

Laptop:

```
{
  "name": "Laptop",
  "processor": "Intel i7",
  "ram": "16GB",
  "storage": "512GB SSD"
}
```

Shoes:

```
{
  "name": "Running Shoes",
  "size": 9,
  "color": "Black",
  "material": "Mesh"
}
```

A document model handles these varying attributes naturally.

## **Key-Value Databases**

### **What is a key-value database?**

A key-value database stores data as pairs:

```
Key → Value
```

Each value is retrieved using its key.

Example:

```
user:101 → Ravi
user:102 → Priya
user:103 → Arjun
```

Think of it like a dictionary in JavaScript.

```
const users = {
  "user:101": "Ravi",
  "user:102": "Priya",
  "user:103": "Arjun"
};

console.log(users["user:101"]);
```

Output:

```
Ravi
```

Redis is a popular in-memory data store commonly used as a key-value database.


### **Redis examples**

Set a value:

```
SET user:101 "Ravi"
```

Get a value:

```
GET user:101
```

Output:

```
"Ravi"
```

Set an expiry time:

```
SET otp:101 "482913" EX 300
```

This stores an OTP with a 300-second expiry.

### **Where is Redis used?**

- Caching.
- Session storage.
- OTP storage.
- Rate limiting.
- Real-time counters.
- Leaderboards.

Example:

Suppose a user logs into your application.

Instead of querying the database repeatedly to retrieve the user's session information, your backend might retrieve it from Redis.

This reduces repeated database work.

Important: Redis is primarily an in-memory data store. It supports persistence options, but its storage and recovery behavior differs from a traditional relational database.

## **Column-Family Databases**

### **What is a column-family database?**

A column-family database organizes data into rows and groups related columns into column families.

It is designed for distributed storage and large-scale data access patterns.

Apache Cassandra is a popular example.

Consider this simplified data:

| user_id | name  | city      | age |
| ------- | ----- | --------- | --- |
| 101     | Ravi  | Hyderabad | 27  |
| 102     | Priya | Chennai   | 25  |
| 103     | Arjun | Bengaluru | 29  |

This looks like a regular table, but Cassandra's data model is based on partition keys, clustering columns and column definitions.

It is not simply a relational table stored vertically.

### **Cassandra concepts**

- Keyspace: Similar to a database namespace.
- Table: Stores rows.
- Partition key: Determines which partition stores a row.
- Clustering columns: Determine the ordering of rows within a partition.

Example Cassandra table:

```
CREATE TABLE employees_by_department (
    department TEXT,
    employee_id INT,
    name TEXT,
    salary INT,
    PRIMARY KEY (department, employee_id)
);
```

Here:

- `department` is the partition key.
- `employee_id` is the clustering column.

The data is organized around department-based partitions.

### **When is Cassandra useful?**

- Large distributed applications.
- High-volume writes.
- Time-series data.
- Event records.
- Applications that need high availability across multiple nodes.

Important: Cassandra is designed around query-driven data modeling. You generally design tables around the queries your application needs rather than expecting arbitrary relational joins.

## **Graph Databases**

### **What is a graph database?**

A graph database stores data as:

- Nodes.
- Relationships (edges).
- Properties.

It is useful when relationships between entities are important.

Neo4j is a popular graph database.

Imagine a social networking application.

Ravi follows Priya.

Priya follows Arjun.

Arjun follows Sneha.

Represent this as:

```
Ravi → Priya → Arjun → Sneha
```

Here:

- Each person is a node.
- Each FOLLOW relationship is an edge.

A graph database makes relationship traversal a core operation.

### **Example Neo4j query**

Create people:

```
CREATE
  (ravi:Person {name: "Ravi"}),
  (priya:Person {name: "Priya"}),
  (arjun:Person {name: "Arjun"});
```

Create relationships:

```
MATCH (r:Person {name: "Ravi"}),
      (p:Person {name: "Priya"})
CREATE (r)-[:FOLLOWS]->(p);
```

Find people Ravi follows:

```
MATCH (r:Person {name: "Ravi"})-[:FOLLOWS]->(person)
RETURN person;
```

### **Where are graph databases used?**

- Social networks.
- Recommendation systems.
- Fraud detection.
- Network topology.
- Knowledge graphs.
- Relationship-heavy applications.

For example, a fraud detection system might investigate whether multiple suspicious accounts share devices, addresses or payment methods.

A graph database helps explore these connected relationships.

## **Compare the four NoSQL types**

| Type          | Data model                           | Example   | Common use                       |
| ------------- | ------------------------------------ | --------- | -------------------------------- |
| Document      | JSON-like documents                  | MongoDB   | Product catalogs, profiles       |
| Key-value     | Key → Value                          | Redis     | Cache, sessions                  |
| Column-family | Partitioned rows and column families | Cassandra | Distributed, high-volume data    |
| Graph         | Nodes and relationships              | Neo4j     | Social networks, fraud detection |

## **SQL vs NoSQL: Detailed comparison**

| Feature          | Relational SQL                                      | NoSQL                                             |
| ---------------- | --------------------------------------------------- | ------------------------------------------------- |
| Data model       | Tables                                              | Multiple models                                   |
| Schema           | Usually predefined                                  | Often more flexible                               |
| Relationships    | Foreign keys and joins                              | Embedding, references or graph edges              |
| Query language   | SQL                                                 | Database-specific APIs/languages                  |
| Transactions     | Strong transactional support                        | Varies by database                                |
| Scaling          | Often vertical, also supports horizontal approaches | Many systems designed for horizontal distribution |
| Data consistency | Strong consistency widely supported                 | Varies by database and configuration              |

Important: These are general tendencies, not absolute rules.

- SQL databases also support horizontal scaling and distributed architectures.
- NoSQL databases also support schemas and transactions.
- Some NoSQL systems provide strong consistency.
- Not every NoSQL database is designed for the same purpose.

## **CAP Theorem**

This is an important distributed systems and database interview topic.

### **What is CAP theorem?**

CAP theorem describes a tradeoff in distributed data systems during a network partition.

CAP stands for:

- Consistency.
- Availability.
- Partition Tolerance.

Let's understand each term.

### **Consistency**

Every successful read returns the latest committed value, according to the system's consistency model.

For example:

A bank account balance changes from ₹5,000 to ₹3,000.

A strongly consistent read should not return the old ₹5,000 after the write has successfully completed under the assumed consistency guarantee.

### **Availability**

Every request received by a non-failing node receives a response.

The response does not necessarily contain the latest value.

For example:

A node responds with an older balance because it has not received the latest update.

The request receives a response, but that response might be stale.

### **Partition Tolerance**

The system continues operating despite communication failures between parts of the distributed system.

For example:

```
Node A  X  Node B
```

The network connection between the nodes fails.

The system experiences a network partition.

### **The CAP tradeoff**

When a network partition occurs, a distributed system must choose between:

- Maintaining consistency by rejecting or delaying some requests.
- Maintaining availability by responding, potentially with stale data.

**CAP theorem**

# **C**

**Consistency**

Latest consistent value

# **A**

**Availability**

Every request gets a response

# **P**

**Partition Tolerance**

Operate despite network partitions

**Key principle:** When a network partition occurs, a distributed system cannot guarantee both consistency and availability for every request.

### **CP systems**

A CP-oriented system prioritizes consistency and partition tolerance.

During a partition, it might reject or delay some requests rather than return potentially stale data.

Example: A distributed banking operation might prefer refusing a transaction over accepting an inconsistent balance.

### **AP systems**

An AP-oriented system prioritizes availability and partition tolerance.

During a partition, it continues responding to requests, but some responses might contain stale data.

The system might reconcile differences after communication is restored.

Example: A social media application might continue showing a slightly outdated follower count.

### **Important CAP clarification**

CAP does not mean a database permanently chooses only two properties.

The tradeoff concerns behavior during a network partition.

When the network is healthy, systems can provide both consistency and availability.

Also, CP and AP describe design choices and guarantees, not a permanent label that explains every operation of a database.

## **Eventual Consistency**

### **What is eventual consistency?**

Eventual consistency means that if no new updates occur and communication continues, replicas will eventually converge to the same value.

Example:

A user updates their profile picture.

The update reaches one database node first.

Other nodes receive the update later.

For a short period, different nodes might return different profile pictures.

Eventually, they converge.

```
Time 1:
Node A → New image
Node B → Old image

Time 2:
Node A → New image
Node B → New image
```

This is useful in systems where temporary stale reads are acceptable.

Examples include some:

- Social media counters.
- Product recommendation data.
- Distributed caches.
- Replicated catalogs.

Do not confuse eventual consistency with a guarantee of immediate consistency.

## **When should you choose SQL or NoSQL?**

Consider an online shopping application.

| Requirement                                    | Possible choice    | Reason                                |
| ---------------------------------------------- | ------------------ | ------------------------------------- |
| Orders and payments                            | PostgreSQL / MySQL | Transactions and relational integrity |
| Product catalog with varying attributes        | MongoDB            | Flexible document model               |
| Session and cache data                         | Redis              | Fast key-value access                 |
| Large-scale event ingestion                    | Cassandra          | Distributed write-oriented workloads  |
| Product recommendations based on relationships | Neo4j              | Relationship traversal                |

A real application often uses more than one database.

This is called polyglot persistence.

It means choosing different storage technologies for different parts of the application.

For example:

```
             Frontend
                |
             Backend
                |
       -------------------
       |        |        |
    MySQL    Redis    MongoDB
    Orders   Cache    Products
```

Each database serves a different purpose.

## **Solved Google interview questions**

**What is NoSQL?**

NoSQL is a category of databases that use non-relational data models or approaches beyond traditional relational SQL databases.

**What are the four major types of NoSQL databases?**

Document, key-value, column-family and graph databases.

**What is the difference between MongoDB and MySQL?**

MySQL is a relational database that organizes data into tables. MongoDB is a document database that stores JSON-like BSON documents.

**What is Redis used for?**

Caching, sessions, rate limiting, counters and other fast key-value operations.

**Why is Cassandra suitable for distributed applications?**

It supports distributed data storage, partitioning and high availability, with a data model designed around predictable query patterns.

**When would you choose Neo4j?**

When relationships and traversals between entities are central to the application, such as fraud detection or social networks.

**What is CAP theorem?**

During a network partition, a distributed data system cannot guarantee both consistency and availability for every request.

**What is eventual consistency?**

Replicas might temporarily contain different values, but they converge if updates stop and synchronization succeeds.

**What is polyglot persistence?**

Using multiple database technologies in one application, selecting each based on its particular workload.

**Is NoSQL always faster than SQL?**

No. Performance depends on the workload, query patterns, indexing, data model, hardware and database implementation.

## **Quick revision**

| Concept              | Remember                                                         |
| -------------------- | ---------------------------------------------------------------- |
| NoSQL                | Not Only SQL                                                     |
| Document DB          | Stores JSON-like documents                                       |
| Key-value DB         | Stores key-value pairs                                           |
| Column-family DB     | Organizes distributed data around partitions and column families |
| Graph DB             | Stores nodes and relationships                                   |
| MongoDB              | Document database                                                |
| Redis                | In-memory key-value data store                                   |
| Cassandra            | Distributed wide-column database                                 |
| Neo4j                | Graph database                                                   |
| CAP                  | Consistency, Availability, Partition Tolerance                   |
| Eventual consistency | Replicas converge over time                                      |
| Polyglot persistence | Multiple database technologies in one application                |

## **DBMS: SQL Window Functions**

Window functions are important for SQL interviews. They help you perform calculations across related rows without combining those rows into a single result.

We'll learn them from the basics, then solve interview problems.

## **What is a window function?**

A window function performs a calculation across a group of related rows called a window.

Unlike aggregate functions with `GROUP BY`, a window function does not collapse multiple rows into one row.

Consider this Employees table:

| employee_id | name  | department  | salary |
| ----------- | ----- | ----------- | ------ |
| 101         | Ravi  | Engineering | 70000  |
| 102         | Priya | HR          | 55000  |
| 103         | Arjun | Engineering | 80000  |
| 104         | Sneha | HR          | 60000  |
| 105         | Kiran | Engineering | 75000  |

Suppose you want to display every employee along with their department's average salary.

Using `GROUP BY`:

```
SELECT
    department,
    AVG(salary) AS average_salary
FROM Employees
GROUP BY department;
```

Output:

| department  | average_salary |
| ----------- | -------------- |
| Engineering | 75000          |
| HR          | 57500          |

Notice that you get only two rows. Individual employee details are no longer present.

Now use a window function:

```
SELECT
    name,
    department,
    salary,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS department_average
FROM Employees;
```

Output:

| name  | department  | salary | department_average |
| ----- | ----------- | ------ | ------------------ |
| Ravi  | Engineering | 70000  | 75000              |
| Priya | HR          | 55000  | 57500              |
| Arjun | Engineering | 80000  | 75000              |
| Sneha | HR          | 60000  | 57500              |
| Kiran | Engineering | 75000  | 75000              |

Every employee remains in the result.

The average salary is calculated separately for each department.

This is the key difference:

- `GROUP BY` combines rows into groups and returns group-level results.
- Window functions calculate across related rows while preserving individual rows.

## **Understanding OVER()**

The `OVER()` clause tells SQL to perform a window calculation.

Example:

```
SELECT
    name,
    salary,
    AVG(salary) OVER() AS company_average
FROM Employees;
```

Output:

| name  | salary | company_average |
| ----- | ------ | --------------- |
| Ravi  | 70000  | 68000           |
| Priya | 55000  | 68000           |
| Arjun | 80000  | 68000           |
| Sneha | 60000  | 68000           |
| Kiran | 75000  | 68000           |

There is no `PARTITION BY`.

So the entire result set is treated as one window.

The average is:

(70000+55000+80000+60000+75000)/5=68000 

## **Understanding PARTITION BY**

`PARTITION BY` divides the rows into separate groups for window calculations.

Example:

```
SELECT
    name,
    department,
    salary,
    AVG(salary) OVER (
        PARTITION BY department
    ) AS department_average
FROM Employees;
```

The database logically creates these partitions:

**Engineering partition**

| Employee | Salary |
| -------- | ------ |
| Ravi     | 70000  |
| Arjun    | 80000  |
| Kiran    | 75000  |

Average: ₹75,000

**HR partition**

| Employee | Salary |
| -------- | ------ |
| Priya    | 55000  |
| Sneha    | 60000  |

Average: ₹57,500

Important:

`PARTITION BY` does not necessarily sort the final output. It only defines the groups used by the window calculation.

## **Understanding ORDER BY inside OVER()**

You can use `ORDER BY` inside the window to define the order in which rows are processed.

Example:

```
SELECT
    name,
    salary,
    ROW_NUMBER() OVER (
        ORDER BY salary DESC
    ) AS row_num
FROM Employees;
```

Output:

| name  | salary | row_num |
| ----- | ------ | ------- |
| Arjun | 80000  | 1       |
| Kiran | 75000  | 2       |
| Ravi  | 70000  | 3       |
| Sneha | 60000  | 4       |
| Priya | 55000  | 5       |

The highest salary receives row number 1.

Notice the distinction:

```
OVER (ORDER BY salary DESC)
```

controls the order used by the window function.

It does not guarantee the final presentation order. Add an outer `ORDER BY` when you need to guarantee the output order.

## **ROW_NUMBER()**

### **What is ROW_NUMBER()?**

`ROW_NUMBER()` assigns a unique sequential number to each row in a window.

Example:

```
SELECT
    name,
    department,
    salary,
    ROW_NUMBER() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS row_num
FROM Employees;
```

Output:

| name  | department  | salary | row_num |
| ----- | ----------- | ------ | ------- |
| Arjun | Engineering | 80000  | 1       |
| Kiran | Engineering | 75000  | 2       |
| Ravi  | Engineering | 70000  | 3       |
| Sneha | HR          | 60000  | 1       |
| Priya | HR          | 55000  | 2       |

What happened?

- Engineering has its own numbering.
- HR has its own numbering.
- The highest salary in each department gets 1.
- Numbering restarts for every partition.

### **What if salaries are equal?**

Suppose two employees earn ₹80,000.

`ROW_NUMBER()` still assigns different numbers.

The order between tied rows is not guaranteed unless you add a tie-breaker.

For predictable results:

```
ROW_NUMBER() OVER (
    PARTITION BY department
    ORDER BY salary DESC, employee_id ASC
)
```

This sorts by salary first, then employee ID.

### **When do you use ROW_NUMBER()?**

- Assigning unique row numbers.
- Pagination.
- Finding the latest record per user.
- Selecting one record from each group.
- Removing duplicate records using a ranking rule.

## **RANK()**

### **What is RANK()?**

`RANK()` assigns the same rank to rows with equal ordering values.

But it leaves gaps after tied ranks.

Suppose we have:

| name  | salary |
| ----- | ------ |
| Arjun | 80000  |
| Kiran | 75000  |
| Ravi  | 75000  |
| Sneha | 60000  |
| Priya | 55000  |

Query:

```
SELECT
    name,
    salary,
    RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM Employees;
```

Output:

| name  | salary | salary_rank |
| ----- | ------ | ----------- |
| Arjun | 80000  | 1           |
| Kiran | 75000  | 2           |
| Ravi  | 75000  | 2           |
| Sneha | 60000  | 4           |
| Priya | 55000  | 5           |

Why does Sneha receive rank 4?

Because two employees share rank 2. The next rank is 4.

## **DENSE_RANK()**

### **What is DENSE_RANK()?**

`DENSE_RANK()` also assigns the same rank to tied values.

But it does not leave gaps.

Using the same salary data:

```
SELECT
    name,
    salary,
    DENSE_RANK() OVER (
        ORDER BY salary DESC
    ) AS salary_rank
FROM Employees;
```

Output:

| name  | salary | salary_rank |
| ----- | ------ | ----------- |
| Arjun | 80000  | 1           |
| Kiran | 75000  | 2           |
| Ravi  | 75000  | 2           |
| Sneha | 60000  | 3           |
| Priya | 55000  | 4           |

### **ROW_NUMBER vs RANK vs DENSE_RANK**

| Salary | ROW_NUMBER | RANK | DENSE_RANK |
| ------ | ---------- | ---- | ---------- |
| 80000  | 1          | 1    | 1          |
| 75000  | 2          | 2    | 2          |
| 75000  | 3          | 2    | 2          |
| 60000  | 4          | 4    | 3          |
| 55000  | 5          | 5    | 4          |

Remember:

- `ROW_NUMBER()` gives every row a unique number.
- `RANK()` gives ties the same rank and leaves gaps.
- `DENSE_RANK()` gives ties the same rank without gaps.

This difference is frequently tested in SQL interviews.

## **LEAD()**

### **What is LEAD()?**

`LEAD()` retrieves a value from a following row in the ordered window.

Example:

```
SELECT
    name,
    salary,
    LEAD(salary) OVER (
        ORDER BY salary DESC
    ) AS next_salary
FROM Employees;
```

Output:

| name  | salary | next_salary |
| ----- | ------ | ----------- |
| Arjun | 80000  | 75000       |
| Kiran | 75000  | 70000       |
| Ravi  | 70000  | 60000       |
| Sneha | 60000  | 55000       |
| Priya | 55000  | NULL        |

For each row, `LEAD()` retrieves the salary from the next row.

The last row has no following row, so it returns `NULL` by default.

You can also specify an offset and a default value.

```
LEAD(salary, 2, 0) OVER (
    ORDER BY salary DESC
)
```

This retrieves the salary two rows ahead. If no such row exists, it returns 0.

## **LAG()**

### **What is LAG()?**

`LAG()` retrieves a value from a preceding row.

```
SELECT
    name,
    salary,
    LAG(salary) OVER (
        ORDER BY salary DESC
    ) AS previous_salary
FROM Employees;
```

Output:

| name  | salary | previous_salary |
| ----- | ------ | --------------- |
| Arjun | 80000  | NULL            |
| Kiran | 75000  | 80000           |
| Ravi  | 70000  | 75000           |
| Sneha | 60000  | 70000           |
| Priya | 55000  | 60000           |

### **LEAD vs LAG**

| Function | Retrieves               |
| -------- | ----------------------- |
| LEAD()   | A following row's value |
| LAG()    | A preceding row's value |

### **Practical use case**

Suppose you track monthly sales:

| month    | sales |
| -------- | ----- |
| January  | 10000 |
| February | 12000 |
| March    | 15000 |

You want to calculate the difference from the previous month.

```
SELECT
    month,
    sales,
    LAG(sales) OVER (
        ORDER BY month_number
    ) AS previous_sales,
    sales - LAG(sales) OVER (
        ORDER BY month_number
    ) AS sales_difference
FROM MonthlySales;
```

Output:

| month    | sales | previous_sales | sales_difference |
| -------- | ----- | -------------- | ---------------- |
| January  | 10000 | NULL           | NULL             |
| February | 12000 | 10000          | 2000             |
| March    | 15000 | 12000          | 3000             |

This is useful for:

- Month-over-month growth.
- Comparing current and previous transactions.
- Detecting changes in prices.
- Analyzing user activity.

## **Aggregate Window Functions**

You can use aggregate functions with `OVER()`.

Common examples:

- `SUM()`
- `AVG()`
- `COUNT()`
- `MIN()`
- `MAX()`

### **Running total**

A running total adds each row's value to the total accumulated so far.

Consider:

| month    | sales |
| -------- | ----- |
| January  | 10000 |
| February | 12000 |
| March    | 15000 |
| April    | 8000  |

Query:

```
SELECT
    month,
    sales,
    SUM(sales) OVER (
        ORDER BY month_number
        ROWS BETWEEN UNBOUNDED PRECEDING
        AND CURRENT ROW
    ) AS running_total
FROM MonthlySales;
```

Output:

| month    | sales | running_total |
| -------- | ----- | ------------- |
| January  | 10000 | 10000         |
| February | 12000 | 22000         |
| March    | 15000 | 37000         |
| April    | 8000  | 45000         |

### **Understanding the window frame**

This part is important:

```
ROWS BETWEEN UNBOUNDED PRECEDING
AND CURRENT ROW
```

It means:

- `UNBOUNDED PRECEDING`: Start from the first row in the window.
- `CURRENT ROW`: End at the current row.

So each row includes all previous rows and itself.

**Running total calculation**

| Month    | Sales | Calculation   | Total |
| -------- | ----- | ------------- | ----- |
| January  | 10000 | 10000         | 10000 |
| February | 12000 | 10000 + 12000 | 22000 |
| March    | 15000 | 22000 + 15000 | 37000 |
| April    | 8000  | 37000 + 8000  | 45000 |

### **Moving average**

A moving average calculates the average over a fixed number of nearby rows.

Suppose you need a three-month moving average.

```
SELECT
    month,
    sales,
    AVG(sales) OVER (
        ORDER BY month_number
        ROWS BETWEEN 2 PRECEDING
        AND CURRENT ROW
    ) AS moving_average
FROM MonthlySales;
```

Output:

| Month    | Sales | Moving average |
| -------- | ----- | -------------- |
| January  | 10000 | 10000          |
| February | 12000 | 11000          |
| March    | 15000 | 12333.33       |
| April    | 8000  | 11666.67       |

How did April's average become ₹11,666.67?

It uses the latest three rows:

(12000+15000+8000)/3=11666.67

The first two rows use fewer than three available rows.

If you need a full three-row average only, you must handle those initial rows separately.

## **Window Functions with PARTITION BY**

You can combine partitioning, ranking and ordering.

Suppose you need to rank employees within each department.

```
SELECT
    name,
    department,
    salary,
    DENSE_RANK() OVER (
        PARTITION BY department
        ORDER BY salary DESC
    ) AS department_rank
FROM Employees;
```

Output:

| name  | department  | salary | department_rank |
| ----- | ----------- | ------ | --------------- |
| Arjun | Engineering | 80000  | 1               |
| Kiran | Engineering | 75000  | 2               |
| Ravi  | Engineering | 70000  | 3               |
| Sneha | HR          | 60000  | 1               |
| Priya | HR          | 55000  | 2               |

The ranking restarts inside each department.

## **Important interview problems**

Let's solve common Google-style SQL problems.

### **Find the second-highest salary**

Suppose salaries are:

| employee | salary |
| -------- | ------ |
| Ravi     | 80000  |
| Priya    | 75000  |
| Arjun    | 75000  |
| Sneha    | 60000  |
| Kiran    | 55000  |

You need the second-highest distinct salary.

Use `DENSE_RANK()`:

```
WITH SalaryRanks AS (
    SELECT
        salary,
        DENSE_RANK() OVER (
            ORDER BY salary DESC
        ) AS salary_rank
    FROM Employees
)
SELECT DISTINCT salary
FROM SalaryRanks
WHERE salary_rank = 2;
```

Output:

| salary |
| ------ |
| 75000  |

Why use `DENSE_RANK()`?

Because both employees earning ₹75,000 share rank 2.

The second-highest distinct salary is ₹75,000.

### **Find the top three employees in each department**

```
WITH RankedEmployees AS (
    SELECT
        employee_id,
        name,
        department,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department
            ORDER BY salary DESC
        ) AS salary_rank
    FROM Employees
)
SELECT *
FROM RankedEmployees
WHERE salary_rank <= 3
ORDER BY department, salary DESC;
```

This returns all employees whose salary ranks are in the top three positions in their department.

Important distinction:

- `ROW_NUMBER() <= 3` returns at most three rows per department.
- `RANK() <= 3` includes ties and might skip rank numbers.
- `DENSE_RANK() <= 3` includes the top three distinct salary levels.

Choose the function based on the requirement.

### **Find the highest-paid employee in each department**

```
WITH RankedEmployees AS (
    SELECT
        name,
        department,
        salary,
        ROW_NUMBER() OVER (
            PARTITION BY department
            ORDER BY salary DESC, employee_id
        ) AS row_num
    FROM Employees
)
SELECT
    name,
    department,
    salary
FROM RankedEmployees
WHERE row_num = 1;
```

This returns exactly one employee per department.

If multiple employees tie for the highest salary and you want all of them, use `RANK()` instead.

### **Find employees earning more than their department average**

```
SELECT
    name,
    department,
    salary
FROM (
    SELECT
        name,
        department,
        salary,
        AVG(salary) OVER (
            PARTITION BY department
        ) AS department_average
    FROM Employees
) AS EmployeeData
WHERE salary > department_average;
```

The inner query calculates the department average for every employee.

The outer query filters employees whose salary exceeds that average.

### **Find the latest order for each customer**

Suppose Orders contains:

| order_id | customer_id | order_date |
| -------- | ----------- | ---------- |
| 1        | 101         | 2026-01-10 |
| 2        | 102         | 2026-01-15 |
| 3        | 101         | 2026-02-05 |
| 4        | 102         | 2026-02-10 |

Query:

```
WITH RankedOrders AS (
    SELECT
        order_id,
        customer_id,
        order_date,
        ROW_NUMBER() OVER (
            PARTITION BY customer_id
            ORDER BY order_date DESC, order_id DESC
        ) AS row_num
    FROM Orders
)
SELECT
    order_id,
    customer_id,
    order_date
FROM RankedOrders
WHERE row_num = 1;
```

Output:

| order_id | customer_id | order_date |
| -------- | ----------- | ---------- |
| 3        | 101         | 2026-02-05 |
| 4        | 102         | 2026-02-10 |

The query creates a separate partition for each customer and ranks the latest order first.

## **Window Functions vs GROUP BY**

| GROUP BY                                                                                   | Window Functions                                             |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------ |
| Combines rows into groups                                                                  | Preserves individual rows                                    |
| Usually returns one row per group                                                          | Returns a result for each input row                          |
| Used for group-level aggregation                                                           | Used for ranking, comparisons and calculations               |
| Cannot directly provide individual row details after grouping unless grouped or aggregated | Can show individual row details alongside group calculations |

Example:

`GROUP BY`:

```
SELECT department, AVG(salary)
FROM Employees
GROUP BY department;
```

Window function:

```
SELECT
    name,
    department,
    AVG(salary) OVER (
        PARTITION BY department
    )
FROM Employees;
```

## **Solved interview questions**

**What is a window function?**

A function that performs calculations across related rows while preserving individual rows in the result.

**What does OVER() do?**

Defines the window of rows used by a window function.

**What does PARTITION BY do?**

Divides rows into groups for independent window calculations.

**What is the difference between ROW_NUMBER() and RANK()?**

ROW_NUMBER assigns a unique number to every row. RANK gives tied rows the same rank and leaves gaps.

**What is the difference between RANK() and DENSE_RANK()?**

RANK leaves gaps after ties. DENSE_RANK does not.

**What is the difference between LEAD() and LAG()?**

LEAD retrieves a value from a following row. LAG retrieves a value from a preceding row.

**How do you calculate a running total?**

Use `SUM()` with an ordered window and a frame ending at the current row.

**How do you find the top three salaries in each department?**

Use `DENSE_RANK()` with `PARTITION BY department` and filter for ranks up to 3.

**Can you use a window function directly in WHERE?**

Generally, no. Window functions are evaluated after WHERE in the logical query processing order. Use a subquery or CTE to filter their results.

**Does PARTITION BY sort the final output?**

No. Use the outer query's ORDER BY to guarantee final output order.

## **Quick revision**

| Function or clause | Purpose                         |
| ------------------ | ------------------------------- |
| OVER()             | Defines the window              |
| PARTITION BY       | Divides rows into groups        |
| ORDER BY           | Defines order inside the window |
| ROW_NUMBER()       | Unique sequential numbering     |
| RANK()             | Ranking with gaps               |
| DENSE_RANK()       | Ranking without gaps            |
| LEAD()             | Reads a following row           |
| LAG()              | Reads a preceding row           |
| SUM() OVER()       | Window total                    |
| AVG() OVER()       | Window average                  |
| ROWS BETWEEN       | Defines a window frame          |

### **One important point**

Window functions are supported by modern versions of major relational databases, including PostgreSQL, MySQL 8.0+, SQL Server and Oracle. Exact syntax and supported features vary.

## **DBMS: Comprehensive SQL and Interview Practice**

We will use one sample database throughout the SQL exercises.

### **Sample database**

`Employees`

| employee_id | name  | department_id | salary | manager_id |
| ----------- | ----- | ------------- | ------ | ---------- |
| 101         | Ravi  | 10            | 70000  | NULL       |
| 102         | Priya | 20            | 60000  | 101        |
| 103         | Arjun | 10            | 80000  | 101        |
| 104         | Sneha | 30            | 50000  | 102        |
| 105         | Kiran | NULL          | 60000  | 101        |
| 106         | Meera | 20            | 90000  | 101        |
| 107         | Dev   | 10            | 80000  | 103        |

`Departments`

| department_id | department_name |
| ------------- | --------------- |
| 10            | Engineering     |
| 20            | HR              |
| 30            | Sales           |
| 40            | Marketing       |

`Orders`

| order_id | customer_id | order_date | amount |
| -------- | ----------- | ---------- | ------ |
| 1        | 201         | 2026-01-10 | 500    |
| 2        | 202         | 2026-01-12 | 800    |
| 3        | 201         | 2026-01-15 | 300    |
| 4        | 203         | 2026-01-18 | 900    |
| 5        | 201         | 2026-01-20 | 700    |

Assume these tables exist and contain the rows shown.

## **SQL interview problems**

### **Find employees who earn more than the company average**

```
SELECT employee_id, name, salary
FROM Employees
WHERE salary > (
    SELECT AVG(salary)
    FROM Employees
);
```

The subquery calculates the average salary across all employees.

The outer query returns employees whose salary exceeds that value.

Average:

(70000+60000+80000+50000+60000+90000+80000)/7 = 70000

Expected result:

| employee_id | name  | salary |
| ----------- | ----- | ------ |
| 103         | Arjun | 80000  |
| 106         | Meera | 90000  |
| 107         | Dev   | 80000  |

Ravi earns exactly the average, so the `>` condition excludes him.

### **Find employees who earn more than their department's average**

```
SELECT e.employee_id, e.name, e.salary, e.department_id
FROM Employees e
WHERE e.department_id IS NOT NULL
  AND e.salary > (
      SELECT AVG(e2.salary)
      FROM Employees e2
      WHERE e2.department_id = e.department_id
  );
```

This is a correlated subquery.

The inner query refers to `e.department_id` from the outer query. It calculates the average for the current employee's department.

Expected result:

| employee_id | name  | salary | department_id |
| ----------- | ----- | ------ | ------------- |
| 103         | Arjun | 80000  | 10            |
| 106         | Meera | 90000  | 20            |

Engineering average = ₹76,666.67.

HR average = ₹75,000.

Sales has only Sneha, so she does not earn more than her department average.

### **Find employees who do not belong to any valid department**

```
SELECT e.employee_id, e.name, e.department_id
FROM Employees e
LEFT JOIN Departments d
    ON e.department_id = d.department_id
WHERE d.department_id IS NULL;
```

Expected result:

| employee_id | name  | department_id |
| ----------- | ----- | ------------- |
| 105         | Kiran | NULL          |

A `LEFT JOIN` keeps every employee. The `WHERE` condition selects employees without a matching department.

This technique is called an anti-join pattern.

### **Find departments that have no employees**

```
SELECT d.department_id, d.department_name
FROM Departments d
LEFT JOIN Employees e
    ON d.department_id = e.department_id
WHERE e.employee_id IS NULL;
```

Expected result:

| department_id | department_name |
| ------------- | --------------- |
| 40            | Marketing       |

The department exists, but no employee references it.

### **Find the second-highest distinct salary**

```
SELECT MAX(salary) AS second_highest_salary
FROM Employees
WHERE salary < (
    SELECT MAX(salary)
    FROM Employees
);
```

Expected result:

| second_highest_salary |
| --------------------- |
| 80000                 |

Why?

- Highest salary is ₹90,000.
- Remove salaries equal to ₹90,000.
- Find the maximum remaining salary.
- The answer is ₹80,000.

This returns the second-highest distinct salary, even when multiple employees share it.

### **Find duplicate salaries**

```
SELECT salary, COUNT(*) AS employee_count
FROM Employees
GROUP BY salary
HAVING COUNT(*) > 1;
```

Expected result:

| salary | employee_count |
| ------ | -------------- |
| 60000  | 2              |
| 80000  | 2              |

`GROUP BY` groups equal salary values. `HAVING` keeps groups containing more than one employee.

### **Find the top two employees by salary in each department**

```
WITH RankedEmployees AS (
    SELECT
        employee_id,
        name,
        department_id,
        salary,
        DENSE_RANK() OVER (
            PARTITION BY department_id
            ORDER BY salary DESC
        ) AS salary_rank
    FROM Employees
    WHERE department_id IS NOT NULL
)
SELECT employee_id, name, department_id, salary
FROM RankedEmployees
WHERE salary_rank <= 2
ORDER BY department_id, salary DESC;
```

Expected result:

| employee_id | name  | department_id | salary |
| ----------- | ----- | ------------- | ------ |
| 103         | Arjun | 10            | 80000  |
| 107         | Dev   | 10            | 80000  |
| 101         | Ravi  | 10            | 70000  |
| 106         | Meera | 20            | 90000  |
| 102         | Priya | 20            | 60000  |
| 104         | Sneha | 30            | 50000  |

Notice that Engineering returns three employees. Arjun and Dev share the highest salary, so both receive rank 1. Ravi receives rank 2.

`DENSE_RANK()` returns the top two distinct salary levels, not necessarily two rows.

### **Calculate each customer's total order amount**

```
SELECT
    customer_id,
    SUM(amount) AS total_amount
FROM Orders
GROUP BY customer_id;
```

Expected result:

| customer_id | total_amount |
| ----------- | ------------ |
| 201         | 1500         |
| 202         | 800          |
| 203         | 900          |

This is a standard aggregation problem.

### **Calculate a running total of orders**

```
SELECT
    order_id,
    customer_id,
    order_date,
    amount,
    SUM(amount) OVER (
        PARTITION BY customer_id
        ORDER BY order_date, order_id
        ROWS BETWEEN UNBOUNDED PRECEDING
                 AND CURRENT ROW
    ) AS running_total
FROM Orders
ORDER BY customer_id, order_date, order_id;
```

Expected result:

| order_id | customer_id | amount | running_total |
| -------- | ----------- | ------ | ------------- |
| 1        | 201         | 500    | 500           |
| 3        | 201         | 300    | 800           |
| 5        | 201         | 700    | 1500          |
| 2        | 202         | 800    | 800           |
| 4        | 203         | 900    | 900           |

The running total resets for each customer because of `PARTITION BY customer_id`.

The explicit `ROWS` frame makes the calculation operate from the first row in the partition through the current row.

## **Transactions and ACID interview scenarios**

### **A bank transfer fails halfway. How does ACID protect the money?**

Suppose a customer transfers ₹1,000 from Account A to Account B.

The transaction performs two operations:

```
BEGIN;

UPDATE Accounts
SET balance = balance - 1000
WHERE account_id = 1;

UPDATE Accounts
SET balance = balance + 1000
WHERE account_id = 2;

COMMIT;
```

If the second update fails, the application must roll back the transaction:

```
ROLLBACK;
```

The four ACID properties explain the expected behavior:

| Property    | What it guarantees                                   | Bank example                                          |
| ----------- | ---------------------------------------------------- | ----------------------------------------------------- |
| Atomicity   | All operations succeed or none do                    | Both account updates succeed, or neither takes effect |
| Consistency | Constraints remain satisfied                         | Balances follow the database's integrity rules        |
| Isolation   | Concurrent transactions do not interfere incorrectly | Simultaneous transfers do not corrupt balances        |
| Durability  | Committed changes survive failures                   | A completed transfer remains recorded after a crash   |

Important distinction: ACID does not automatically enforce every business rule. You must define constraints and transaction logic correctly.

### **Two users try to book the last ticket. What can go wrong?**

Suppose only one ticket remains.

Both users read:

```
Available tickets = 1
```

Both then attempt to book it.

Without suitable concurrency control, both might succeed. This is a race condition.

One solution is an atomic conditional update:

```
UPDATE Events
SET available_tickets = available_tickets - 1
WHERE event_id = 101
  AND available_tickets > 0;
```

Then check the affected row count:

- One affected row means the booking acquired the ticket.
- Zero affected rows means no ticket was available.

The check and update happen as one database operation. This avoids the unsafe separate read-then-update pattern.

For a complete booking, perform the ticket update and booking-record insertion in the same transaction.

### **Explain the four isolation levels with examples**

| Isolation level  | Dirty reads | Non-repeatable reads | Phantom reads         |
| ---------------- | ----------- | -------------------- | --------------------- |
| Read Uncommitted | Possible    | Possible             | Possible              |
| Read Committed   | Prevented   | Possible             | Possible              |
| Repeatable Read  | Prevented   | Prevented            | Standard permits them |
| Serializable     | Prevented   | Prevented            | Prevented             |

These are the SQL standard's general guarantees. Actual behavior differs across database systems.

A dirty read happens when one transaction reads another transaction's uncommitted change.

A non-repeatable read happens when a transaction reads the same row twice and gets different committed values.

A phantom read happens when the same range query returns a different set of rows because another transaction inserted or deleted matching rows.

Interview example:

Transaction A:

```
BEGIN;

SELECT salary
FROM Employees
WHERE employee_id = 101;
```

Transaction B:

```
UPDATE Employees
SET salary = 75000
WHERE employee_id = 101;

COMMIT;
```

Transaction A repeats its SELECT.

- Under Read Committed, it might see the new salary.
- Under Repeatable Read, it normally sees the same row version throughout the transaction.
- Under Serializable, the database enforces an outcome equivalent to some serial execution.

### **What is optimistic concurrency control?**

Optimistic concurrency assumes conflicts are relatively uncommon.

A table stores a version number:

| employee_id | salary | version |
| ----------- | ------ | ------- |
| 101         | 70000  | 3       |

An application reads version 3. Before saving, it checks whether the version is still 3.

```
UPDATE Employees
SET salary = 75000,
    version = version + 1
WHERE employee_id = 101
  AND version = 3;
```

If one row is updated, the operation succeeds.

If zero rows are updated, another transaction changed the record first. The application must reload and resolve the conflict.

This is useful when conflicts are uncommon and locking every read would be expensive.

## **Normalization interview problems**

### **Identify the problem in this table**

| student_id | student_name | course_id | course_name | instructor |
| ---------- | ------------ | --------- | ----------- | ---------- |
| 1          | Ravi         | 101       | SQL         | Meera      |
| 1          | Ravi         | 102       | Java        | Arjun      |
| 2          | Priya        | 101       | SQL         | Meera      |

Suppose the business rules are:

- Each student has one student name.
- Each course has one course name and one instructor.
- A student can enroll in multiple courses.

The candidate key is `(student_id, course_id)`.

Functional dependencies:

```
student_id → student_name

course_id → course_name, instructor

(student_id, course_id) → all attributes
```

The table violates 2NF because `student_name` depends only on part of the composite key. Course details also depend only on `course_id`.

Decompose it into three tables.

`Students`

| student_id | student_name |
| ---------- | ------------ |
| 1          | Ravi         |
| 2          | Priya        |

`Courses`

| course_id | course_name | instructor |
| --------- | ----------- | ---------- |
| 101       | SQL         | Meera      |
| 102       | Java        | Arjun      |

`Enrollments`

| student_id | course_id |
| ---------- | --------- |
| 1          | 101       |
| 1          | 102       |
| 2          | 101       |

Now each fact is stored in the appropriate table.

This reduces duplication and prevents update anomalies. For example, changing the SQL instructor requires one update in `Courses`, not an update to every student's enrollment row.

### **Find a candidate key from functional dependencies**

Consider relation:

```
R(A, B, C, D)
```

Functional dependencies:

```
A → B
B → C
C → D
```

Find the candidate key.

Start with A's closure:

```
A+
= {A}
= {A, B}
= {A, B, C}
= {A, B, C, D}
```

A determines every attribute. Therefore, A is a superkey.

It is also minimal because A alone is sufficient.

So the candidate key is:

```
A
```

Because A is the candidate key, the relation satisfies BCNF for these dependencies: every non-trivial determinant is a superkey.

### **How do you recognize 3NF and BCNF violations?**

Suppose:

```
StudentID → DepartmentID
DepartmentID → DepartmentName
```

Then:

```
StudentID → DepartmentName
```

through DepartmentID.

This creates a transitive dependency if StudentID is the key and DepartmentName is a non-key attribute.

A suitable decomposition is:

`Students(StudentID, DepartmentID)`

`Departments(DepartmentID, DepartmentName)`

Remember the formal distinction:

- 3NF permits a non-superkey determinant when the dependent attribute is prime, meaning it belongs to at least one candidate key.
- BCNF requires every determinant in every non-trivial functional dependency to be a superkey.

BCNF is stricter than 3NF. A BCNF decomposition does not always preserve every functional dependency.

## **Indexing and query optimization interview scenarios**

### **You have this query. Which index would you consider?**

```
SELECT *
FROM Orders
WHERE customer_id = 201
  AND order_date >= '2026-01-01'
ORDER BY order_date;
```

A useful composite index is:

```
CREATE INDEX idx_orders_customer_date
ON Orders(customer_id, order_date);
```

Why this order?

- `customer_id` is tested for equality.
- `order_date` is used for a range condition and sorting.
- The index places entries in customer and then date order.

This index is a good candidate for this query. The optimizer still decides whether using it is cheaper than scanning the table.

### **Why might a database ignore an index?**

Common reasons:

- The table is small. A full scan might cost less.
- The query returns a large percentage of the table.
- The indexed column has low selectivity.
- The query applies a function or transformation that prevents efficient use of the index.
- Statistics are stale or estimates are inaccurate.
- The index does not match the query's filtering and sorting pattern.

For example:

```
SELECT *
FROM Employees
WHERE LOWER(name) = 'ravi';
```

A normal index on `name` might not support this expression efficiently.

Depending on the DBMS, you might create an expression index:

```
CREATE INDEX idx_employee_lower_name
ON Employees(LOWER(name));
```

Or store and search a normalized value.

### **What is a covering index?**

A covering index contains all the columns needed by a query.

For example:

```
SELECT customer_id, order_date, amount
FROM Orders
WHERE customer_id = 201;
```

An index on:

```
CREATE INDEX idx_orders_covering
ON Orders(customer_id, order_date, amount);
```

contains the filtering and selected columns.

The database might satisfy the query from the index without fetching the corresponding table rows. This is called an index-only or covering access path, depending on the DBMS.

### **Explain the N+1 query problem**

Suppose an application needs to display 100 employees and their department names.

It first runs one query:

```
SELECT *
FROM Employees;
```

Then it runs one department query for each employee.

That creates:

```
1 query to fetch employees
100 queries to fetch departments
101 queries total
```

This is the N+1 query problem.

One solution is a JOIN:

```
SELECT
    e.employee_id,
    e.name,
    d.department_name
FROM Employees e
LEFT JOIN Departments d
    ON e.department_id = d.department_id;
```

This fetches the required information in one query.

Other solutions include batch fetching and carefully configured eager loading in an ORM.

### **How do you investigate a slow query?**

A practical sequence:

- Reproduce the query with representative data.
- Run `EXPLAIN` to inspect the estimated execution plan.
- Where supported, use `EXPLAIN ANALYZE` to inspect actual execution.
- Check whether the database scans the entire table.
- Inspect join order, join algorithms, row estimates, and index usage.
- Check whether filters are selective.
- Review indexes and table statistics.
- Reduce unnecessary columns and rows.
- Check for repeated application queries such as N+1.
- Measure again after each change.

Important: `EXPLAIN ANALYZE` executes the query in systems such as PostgreSQL. Be careful with statements that modify data.

## **Recovery and database deadlocks**

### **A database crashes after a transaction commits. How does it recover?**

Databases use transaction logs to recover changes.

A key concept is Write-Ahead Logging, or WAL.

The basic rule is:

The required log record must reach durable storage before the corresponding modified data page is written to the database files.

Why?

Suppose a transaction updates a balance and commits. The data page has not yet been written to its final location when the system crashes.

The log provides enough information for recovery.

Two important operations are:

- REDO: reapply changes when necessary.
- UNDO: reverse incomplete transactions when necessary.

A simplified recovery example:

| Transaction | Status at crash                        | Recovery action              |
| ----------- | -------------------------------------- | ---------------------------- |
| T1          | Committed, data page not fully written | REDO if required             |
| T2          | Incomplete                             | UNDO its uncommitted changes |

A checkpoint helps recovery by recording a known recovery position. It reduces the amount of log that needs to be examined, though exact checkpoint behavior differs across database systems.

### **How does a database detect a deadlock?**

Suppose:

- Transaction T1 holds Lock A and waits for Lock B.
- Transaction T2 holds Lock B and waits for Lock A.

The wait-for graph looks like:

```
T1 ───waits for───> T2
 ^                  |
 |                  |
 └────waits for─────┘
```

The cycle indicates a deadlock in this usual lock-based model.

The database selects a victim transaction, rolls it back, and releases its locks. The other transaction then proceeds.

A good application should handle deadlock errors and retry the failed transaction when safe.

### **How do you reduce deadlocks?**

- Acquire locks in a consistent order.
- Keep transactions short.
- Avoid unnecessary updates.
- Access only the rows needed.
- Avoid waiting for user interaction while holding locks.
- Retry transactions after deadlock failures when appropriate.

Deadlock and starvation are different.

- Deadlock: transactions block one another in a cycle.
- Starvation: a transaction waits indefinitely because other transactions keep getting priority.

## **Views, procedures, functions and triggers**

### **When would you use a view?**

A view stores a SQL query definition and presents its result like a table.

```
CREATE VIEW EmployeeDepartments AS
SELECT
    e.employee_id,
    e.name,
    d.department_name
FROM Employees e
LEFT JOIN Departments d
    ON e.department_id = d.department_id;
```

Then:

```
SELECT *
FROM EmployeeDepartments;
```

Common uses:

- Simplify complex queries.
- Restrict access to selected columns or rows.
- Provide a consistent interface to underlying tables.

A regular view generally does not store its query result.

### **What is a materialized view?**

A materialized view stores the result of a query.

It is useful for expensive reports and repeated aggregations.

Example:

```
CREATE MATERIALIZED VIEW DepartmentSalarySummary AS
SELECT
    department_id,
    AVG(salary) AS average_salary
FROM Employees
GROUP BY department_id;
```

The stored result needs refreshing when underlying data changes. Refresh mechanisms and automatic-update support vary by DBMS.

### **Stored procedure vs function vs trigger**

| Feature      | Stored procedure     | Function                                                    | Trigger                                    |
| ------------ | -------------------- | ----------------------------------------------------------- | ------------------------------------------ |
| How it runs  | Called explicitly    | Called explicitly or used in expressions, depending on DBMS | Runs automatically on a triggering event   |
| Main purpose | Perform an operation | Return a calculated value or result                         | Enforce or automate event-related behavior |
| Example      | Process a payment    | Calculate tax                                               | Record salary changes                      |

Example trigger use case:

When an employee's salary changes, insert the old and new salary into an audit table.

A trigger is useful when the database itself must enforce or record an action regardless of which application performs the update.

Avoid putting every business rule into triggers. Hidden side effects make applications harder to understand and debug.

## **NoSQL and distributed database scenarios**

### **When would you choose SQL over NoSQL?**

Choose a relational database when:

- Data has clear relationships.
- Transactions across related records matter.
- You need joins and complex queries.
- Strong integrity constraints are important.

Choose a NoSQL database when its data model and distribution characteristics fit the workload.

Examples:

| Requirement                        | Possible choice     |
| ---------------------------------- | ------------------- |
| Banking transactions               | PostgreSQL or MySQL |
| Flexible product documents         | MongoDB             |
| Session and cache storage          | Redis               |
| Large distributed event workloads  | Cassandra           |
| Relationship-heavy recommendations | Neo4j               |

These are typical choices, not strict rules. Modern databases overlap in capabilities.

### **Explain CAP theorem with a practical example**

CAP describes three properties:

- Consistency: every successful read gets the latest committed value, under the chosen consistency model.
- Availability: every request to a non-failed node receives a response.
- Partition tolerance: the system continues operating despite communication failures between nodes.

During a network partition, a distributed system must make a tradeoff between consistency and availability for affected operations.

A CP-style system might reject or delay some requests to avoid returning conflicting data.

An AP-style system might continue accepting requests and reconcile conflicting updates later.

CAP does not mean a database permanently chooses only two properties. The tradeoff matters during a partition.

### **What is replication?**

Replication means keeping copies of data on multiple database nodes.

Common reasons:

- Improve availability.
- Support read traffic.
- Recover from node failures.
- Place data closer to users.

In primary-replica replication:

```
          Application
               |
               v
          Primary DB
               |
          Replication
          /         \
         v           v
    Replica 1    Replica 2
```

The primary generally handles writes. Replicas can serve reads, depending on the design.

A replication delay can cause stale reads. For example, a user updates their profile on the primary and immediately reads from a replica that has not received the update yet.

### **What is sharding?**

Sharding splits a dataset across multiple database nodes.

For example, customer records might be distributed using:

```
Shard 1: customer_id 1–100000
Shard 2: customer_id 100001–200000
Shard 3: customer_id 200001–300000
```

This is range-based sharding.

Another approach uses a hash of the customer ID.

A good shard key distributes data evenly and supports common queries. A poor shard key creates hotspots or forces queries to contact many shards.

Replication creates copies. Sharding divides the data. A system can use both.

## **Database design interview scenarios**

### **Design a basic e-commerce database**

Start with the core entities:

- Customers
- Products
- Orders
- OrderItems
- Payments

A possible relational design:

```
CREATE TABLE Customers (
    customer_id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL
);

CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(150) NOT NULL,
    price DECIMAL(10, 2) NOT NULL
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date TIMESTAMP NOT NULL,
    status VARCHAR(30) NOT NULL,
    FOREIGN KEY (customer_id)
        REFERENCES Customers(customer_id)
);

CREATE TABLE OrderItems (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10, 2) NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id)
        REFERENCES Orders(order_id),
    FOREIGN KEY (product_id)
        REFERENCES Products(product_id)
);

CREATE TABLE Payments (
    payment_id INT PRIMARY KEY,
    order_id INT NOT NULL,
    amount DECIMAL(10, 2) NOT NULL,
    payment_status VARCHAR(30) NOT NULL,
    FOREIGN KEY (order_id)
        REFERENCES Orders(order_id)
);
```

Why do we store `unit_price` in `OrderItems`?

A product's current price might change after the order. The order must preserve the price the customer agreed to pay.

Why is `OrderItems` a separate table?

One order can contain multiple products, and one product can appear in multiple orders. This is a many-to-many relationship resolved through a junction table.

Why use `DECIMAL` for money?

It represents decimal values exactly within its defined precision and scale. Floating-point types can introduce rounding errors.

### **Design a ticket-booking system**

Core tables:

```
Events
------
event_id
event_name
available_tickets

Bookings
--------
booking_id
user_id
event_id
booking_status
created_at
```

A booking flow should:

- Start a transaction.
- Atomically reserve an available ticket.
- Insert the booking record.
- Commit both operations together.
- Roll back if the booking insertion fails.

The conditional update shown earlier prevents two users from claiming the same last ticket.

For more complex systems, you also need to consider payment confirmation, reservation expiry, retries, idempotency, and distributed transaction boundaries.

### **What is idempotency, and why does booking need it?**

An operation is idempotent when repeating the same request has the same intended effect as performing it once.

Suppose a customer clicks Pay, but the network times out. The customer retries.

Without protection, the application might create two payments or two bookings.

An idempotency key identifies the logical request:

```
idempotency_key = "booking-request-abc123"
```

The server stores the key with the operation result. If the same request arrives again, it returns the existing result rather than creating another booking.

This is an application and database design technique. It is especially important when clients retry requests after uncertain failures.

## **Rapid-fire DBMS questions**

### **What is the difference between DELETE, TRUNCATE and DROP?**

| Command  | Effect                                   |
| -------- | ---------------------------------------- |
| DELETE   | Removes selected rows or all rows        |
| TRUNCATE | Removes all rows while keeping the table |
| DROP     | Removes the table itself                 |

`DELETE` supports a `WHERE` condition. `TRUNCATE` generally does not. Transactional behavior, identity reset, and rollback support vary by database.

### **What is the difference between primary key and unique key?**

- A primary key uniquely identifies each row and does not allow NULL.
- A table has one primary key constraint, which can contain multiple columns.
- A table can have multiple UNIQUE constraints.
- NULL handling in UNIQUE constraints differs across DBMSs.

### **What is the difference between UNION and UNION ALL?**

- `UNION` combines results and removes duplicates.
- `UNION ALL` combines results and retains duplicates.
- `UNION ALL` generally requires less work because it does not eliminate duplicates.

### **What is the difference between WHERE and HAVING?**

- `WHERE` filters individual rows before grouping.
- `HAVING` filters groups after grouping.

### **What is the difference between a clustered and non-clustered index?**

A clustered index determines or represents the table's primary data organization, depending on the database.

A non-clustered index is a separate index structure that points to the underlying rows.

Implementation differs significantly. For example, InnoDB organizes table data using the primary key, while PostgreSQL does not automatically reorder table storage when a primary key is created.

### **What is a composite index?**

An index containing multiple columns.

```
CREATE INDEX idx_employee_department_salary
ON Employees(department_id, salary);
```

The column order matters. In many systems, the index efficiently supports lookups using the leading column or leading column combination.

### **What is a database connection pool?**

Instead of opening a new database connection for every request, an application maintains a pool of reusable connections.

Benefits:

- Reduces connection creation overhead.
- Limits database connection usage.
- Improves application efficiency under load.

### **What is the difference between replication and sharding?**

Replication creates copies of data across nodes.

Sharding splits data across nodes.

Replication helps availability and read scaling. Sharding helps distribute storage and workload.

### **What is a database constraint?**

A rule enforced by the database to protect data integrity.

Examples include:

- `PRIMARY KEY`
- `FOREIGN KEY`
- `UNIQUE`
- `NOT NULL`
- `CHECK`

### **Why should passwords not be stored as plain text?**

A database leak would expose users' actual passwords.

Applications should store passwords using a suitable password-hashing algorithm with a unique salt, such as Argon2id or bcrypt. Passwords should not be encrypted for later recovery or stored as plain text.

DBMS: Advanced Internals and Distributed Databases

This is the final DBMS lesson. We will look inside the database engine and understand how it stores data, handles memory, manages connections, and operates across multiple servers.
Database storage internals
How does a database store a table?
You write:
INSERT INTO Employees
(employee_id, name, salary)
VALUES
(101, 'Ravi', 70000);


The database does not normally store each row as a separate operating-system file.

Instead, it organizes data into structures such as:
Database
   |
   v
Tablespace / Database files
   |
   v
Pages
   |
   v
Rows / Records
   |
   v
Column values


A page is a fixed-size unit of database storage and I/O.

Common page sizes include 4 KB, 8 KB and 16 KB, depending on the database system and configuration.

For example, PostgreSQL commonly uses 8 KB pages by default. InnoDB commonly uses 16 KB pages by default.

A page might contain several employee records:
Page
+--------------------------------+
| Page Header                    |
+--------------------------------+
| Record 1: 101, Ravi, 70000      |
| Record 2: 102, Priya, 60000     |
| Record 3: 103, Arjun, 80000     |
+--------------------------------+
| Free Space                     |
+--------------------------------+
| Row Pointers / Page Metadata   |
+--------------------------------+


The exact layout varies by storage engine.
What is a database page?
A page is the basic unit used to organize and transfer blocks of table or index data.

When a database needs a row, it often reads the page containing that row rather than reading only the individual row.

Why does this matter?

Suppose a query needs 10 rows stored on the same page.

The database might fetch the page once and access all 10 rows from memory.

If those rows are spread across 10 different pages, it might need more page reads.

This is one reason physical data organization and locality affect performance.
What is a storage engine?
A storage engine is the component responsible for storing, retrieving, and managing table data.

Different database systems use different storage engines.

Examples:
- MySQL supports InnoDB and other storage engines.
- PostgreSQL uses its own storage and table access mechanisms rather than MySQL-style pluggable storage engines.
- SQLite uses a page-based storage architecture.
InnoDB provides features such as transactions, row-level locking, foreign keys, and crash recovery.
What is a buffer pool?
Reading data from storage is generally slower than reading data from memory.

Databases therefore keep frequently used data pages in memory.

In InnoDB, this memory area is called the buffer pool.
             SQL Query
                 |
                 v
          Database Engine
                 |
                 v
           Buffer Pool
             /     \
            /       \
      Page found   Page missing
          |             |
          v             v
      Use memory    Read from disk
                        |
                        v
                  Load into memory
                        |
                        v
                    Use page


The buffer pool caches both table and index pages.

When a page is modified, it becomes a dirty page. The database writes dirty pages back to storage later, following its recovery and durability rules.
What is a cache hit and cache miss?
Cache hit:

The requested page is already in memory.

Cache miss:

The requested page is not in memory, so the database needs to fetch it from storage.

Example:
- First query accesses a page that is not cached. It causes a cache miss.
- A later query accesses the same page while it remains cached. It gets a cache hit.
A high cache-hit ratio often helps performance, but it does not guarantee a fast query. Poor query design, CPU work, locking, and network delays still matter.
What happens when a database updates a row?
Consider:
UPDATE Employees
SET salary = 75000
WHERE employee_id = 101;


A simplified sequence:
1. The database identifies the required row.
2. It finds the page containing the row.
3. It obtains the necessary locks or uses the relevant concurrency mechanisms.
4. It records the change in its transaction log.
5. It modifies the in-memory page.
6. The transaction commits according to the database's durability rules.
7. The modified page is written to storage, often later.
The exact order and mechanisms vary across database systems.

The key idea: a successful commit does not necessarily mean every modified table page has already been written to its final data-file location. The transaction log supports recovery.
Database architecture and connection management
What is client-server database architecture?
A typical application uses a database server to manage data.
User
 |
 v
Vue Frontend
 |
 v
Backend API
 |
 v
Database Driver
 |
 v
Database Server
 |
 v
Storage


For example, when you open an employee details page:
1. Vue sends an HTTP request to the backend.
2. The backend validates the request.
3. The backend sends an SQL query through a database driver.
4. The database executes the query.
5. The database returns the result.
6. The backend sends a response to Vue.
The frontend normally should not connect directly to a production database. The backend protects database credentials and enforces authorization and business rules.
What is a database connection?
A connection is a communication session between an application and a database server.

It allows the application to send queries and receive results.

Opening a new connection has overhead. The database must allocate resources, authenticate the client, and initialize session state.

Opening a new connection for every request is inefficient.
What is connection pooling?
Connection pooling keeps a group of database connections ready for reuse.
Without connection pooling
Application requests

Open DB connection

Open DB connection

Open DB connection



With connection pooling
Application requests

Connection pool
DB 1

DB 2

DB 3


Connections are reused by incoming requests.

Suppose your backend receives 100 requests at once and has a pool of 10 connections.
- Up to 10 requests use database connections at the same time.
- Other requests wait for a connection to become available.
- Once a request finishes, its connection returns to the pool.
A pool needs sensible limits. Too many connections consume database memory and resources. Too few connections create unnecessary waiting.
What happens when all connections are occupied?
New requests wait in a connection queue until:
- A connection becomes available.
- A configured timeout expires.
- The application returns an error.
This is why connection-pool size and timeout configuration matter in production.
Replication and failover
What is primary-replica replication?
Replication maintains copies of database data on other servers.
                Application
                     |
                     v
                Primary DB
                     |
               Replication log
                /          \
               v            v
          Replica A     Replica B


The primary usually handles writes. Replicas receive changes and might serve read queries.

Benefits:
- Read scaling.
- High availability.
- Disaster recovery.
- Additional copies of important data.
Synchronous vs asynchronous replication
Synchronous replication waits for the required replica acknowledgement before the primary confirms a commit, according to the configured replication protocol.

Asynchronous replication allows the primary to confirm a commit without waiting for replicas to receive the change.
Synchronous	Asynchronous
Stronger commit acknowledgement guarantees	Lower write latency in many setups
Replication delay affects commit latency	Replicas might temporarily contain old data
Useful when replica acknowledgement matters	Useful when performance and availability tradeoffs favor it

Actual guarantees depend on the replication protocol and configuration.
What is replication lag?
Replication lag is the delay between a change being committed on the primary and becoming visible on a replica.

Example:
1. You update your profile name.
2. The primary stores the new name.
3. Your next read goes to a replica.
4. The replica has not received the update yet.
5. You temporarily see your old name.
This is called a stale read.

A common solution is read-after-write routing: send a user's immediate read to the primary or to a replica known to have applied the required change.
What is database failover?
Failover means switching database service to another server when the current primary fails.

Example:
Before failure:

Application → Primary A
                  |
                  v
              Replica B

After failover:

Application → Primary B


The replica is promoted to primary.

Important concerns:
- Was all committed data replicated?
- How quickly can the new primary become available?
- How does the application learn the new primary address?
- How do you prevent two servers from accepting writes as primary?
The last problem is called split-brain.
What is split-brain?
Split-brain happens when multiple database nodes believe they are the active primary and accept conflicting writes.

This can create inconsistent data.

Systems use mechanisms such as quorum, leader election, and fencing to prevent or limit this situation.

A fencing mechanism prevents an old leader from continuing to act as the valid leader after a new one takes over.
Partitioning and distributed transactions
What is partitioning?
Partitioning divides a large table into smaller logical pieces.

For example, an Orders table might be partitioned by year:
Orders
  |
  +-- Orders_2024
  |
  +-- Orders_2025
  |
  +-- Orders_2026


A query for 2026 orders might access only the relevant partition. This is called partition pruning.

Example using PostgreSQL-style range partitioning:
CREATE TABLE Orders (
    order_id BIGINT,
    order_date DATE NOT NULL,
    amount DECIMAL(10, 2)
)
PARTITION BY RANGE (order_date);


Partitioning is useful for large datasets, retention policies, and queries that filter on the partition key.
Partitioning vs sharding
These terms are related but not identical.
Partitioning	Sharding
Splits a table or dataset into partitions	Distributes partitions across multiple database nodes
Often managed within one database system	Typically involves multiple servers
Helps manage large tables and query access	Helps distribute storage and workload

Sharding is a form of horizontal data distribution.
What is a distributed transaction?
A distributed transaction involves changes across multiple independent systems or database nodes.

Example:

An online order might involve:
- Order database.
- Inventory database.
- Payment service.
The system needs to coordinate these operations.

One traditional approach is two-phase commit.
What is two-phase commit (2PC)?
Two-phase commit coordinates a transaction across multiple participants.

Phase 1: Prepare
- The coordinator asks every participant whether it is ready to commit.
- Each participant prepares its transaction and reports success or failure.
Phase 2: Commit or abort
- If all participants vote yes, the coordinator tells them to commit.
- If any participant votes no, the coordinator tells them to abort.
Two-phase commit
Coordinator
Phase 1: Prepare request
Inventory DB
Ready


Payment DB
Ready



Phase 2: Commit if all participants are ready
Commit decision

The main drawback is that participants might hold resources while waiting for the coordinator's decision. Coordinator failures can leave participants blocked.

2PC is useful for atomic coordination, but it introduces operational complexity.
What is the Saga pattern?
The Saga pattern coordinates a business transaction through a sequence of local transactions.

Example: placing an order.
Create Order
     |
     v
Reserve Inventory
     |
     v
Process Payment
     |
     v
Confirm Order


If payment fails after inventory reservation, a compensating action releases the reserved inventory.

A compensation is a new business operation that reverses the effect of an earlier operation. It is not necessarily a database rollback.

Sagas are common in microservices because one global ACID transaction across all services is often impractical.
Two-phase commit vs Saga
Two-phase commit	Saga
Coordinates atomic commit across participants	Coordinates a sequence of local transactions
Participants prepare before commit	Each step commits independently
Can block while waiting	Uses compensating actions after failures
Stronger atomic transaction model	Eventual business consistency

Consistency models in distributed systems
What is strong consistency?
After a successful write, subsequent reads return the latest committed value, subject to the system's consistency guarantees.

Example:
Write: balance = 5000
Read:  balance = 5000


The user does not see an older value after the write has been acknowledged.
What is eventual consistency?
Replicas might temporarily return different values, but they converge if updates stop and replication completes.

Example:
Time 1:
Primary: 5000
Replica: 4500

Time 2:
Primary: 5000
Replica: 5000


Eventual consistency is useful for some distributed applications where temporary stale reads are acceptable.
What is read-after-write consistency?
If a user writes a value and then reads it, they should see their own update.

Example:
- You update your profile picture.
- You immediately open your profile.
- You see the new picture.
A system might achieve this by routing the read to the primary or by tracking replication progress.
What is quorum?
A quorum is a minimum number of nodes that must participate or agree for an operation to proceed.

Suppose a distributed database has 5 replicas.

A majority quorum is:
\[
\left\lfloor \frac{5}{2} \right\rfloor + 1 = 3
\]

Three nodes form a majority.

In systems using quorum reads and writes, the read and write quorum sizes are chosen to provide the required overlap and consistency guarantees. A majority alone does not guarantee strong consistency in every replication protocol.
DBMS interview questions: advanced concepts
What is the difference between a buffer pool and a connection pool?
A buffer pool caches database data and index pages in memory.

A connection pool reuses communication connections between the application and database.

They solve different problems.
What is a dirty page?
A dirty page is a page in memory that has been modified but has not yet been written to its corresponding database storage location.

The database uses its recovery mechanisms to ensure committed changes survive crashes.
What is a checkpoint?
A checkpoint records a recovery position and helps the database limit recovery work after a crash.

Depending on the DBMS, checkpoint processing also coordinates writing modified pages to storage.
What is a hot spot in sharding?
A hot spot occurs when one shard receives a disproportionate amount of traffic.

For example, if most new orders belong to one customer and the shard key is customer ID, one shard might receive much more traffic than others.

Solutions include choosing a better shard key, distributing high-volume entities, or using additional partitioning strategies.
What is a write-ahead log?
A write-ahead log records database changes before the corresponding modified data pages are written to their final storage locations.

It supports crash recovery through operations such as redo and undo.
Why is a database index usually a tree?
Balanced tree indexes support efficient searches, insertions, deletions, and range queries.

B+ trees are widely used because their leaf-level entries support efficient sequential and range access.

Hash indexes are also useful for equality lookups, depending on the DBMS.
What is the difference between horizontal and vertical scaling?
Horizontal scaling adds more servers.

Vertical scaling increases the resources of one server, such as CPU, RAM, or storage.
Horizontal	Vertical
Add database nodes	Upgrade one database server
Supports distributed workloads	Simpler architecture in many cases
Requires coordination and distribution	Limited by machine capacity

What is database normalization's tradeoff in large systems?
Normalization reduces duplicate data and protects consistency.

However, queries might need more joins to retrieve related information.

Some systems selectively denormalize data to improve read performance. This introduces additional work to keep duplicated data consistent.
What is the difference between OLTP and OLAP?
OLTP means Online Transaction Processing.

It handles operational transactions such as:
- Placing orders.
- Transferring money.
- Updating employee records.
OLAP means Online Analytical Processing.

It handles analytical queries such as:
- Monthly revenue reports.
- Sales trends.
- Customer behavior analysis.
OLTP	OLAP
Frequent short transactions	Complex analytical queries
Many inserts and updates	Often large scans and aggregations
Operational workloads	Reporting and analytics
Usually normalized schemas	Often dimensional or denormalized schemas

A data warehouse is commonly designed for analytical workloads.
What is a star schema?
A star schema is a common data warehouse design.

It has a central fact table connected to dimension tables.
             Customers
                 |
                 |
Products ---- Sales Fact ---- Dates
                 |
                 |
               Stores


The fact table stores measurable events such as sales quantity and revenue.

Dimension tables describe the context, such as customer, product, date, and store.

This design makes analytical queries easier to understand and execute.
