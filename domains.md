# Nirvana Domain Structure

## System Domain

Each Nirvana installation on a particular system is a system domain.

## Platform Domain

System domain can contain one or more platform domains. Platform domain
corresponds to the Nirvana implementation for some platform. For
example, on 64-bit computer we can have 64-bit platform, 32-bit
platform, Java platform etc.

## Protection Domain

Protection domain is an isolated virtual memory space in a particular
platform. It is like a process in the conventional operation systems.
Usually, protection domain has an user information and corresponding
rights. On systems without the virtual memory protection, each platform
contains only one protection domain.

---
**NOTE**

Nirvana uses shared memory for passing data between different protection
domains, but does this in a secure way: one PD can write to another PD
memory, but can not read from it.

---

## Module

Module is a binary file loaded into some protection domain. Nirvana uses
it's own binary format OLF (Object Loadable Format) which actually is
slightly modified executable format of the host OS (EXE or ELF).

## Execution Domain

Execution domain is a **coroutine** which executes some request.
Execution domain belongs to a some protection domain and contains a
processor context and stack. Each execution domain has a **deadline** -
the point of time when the work must be completed. Execution domains
enter into synchronization domains, one per a time, do something inside
and leaves them.

If an execution domain has infinite deadline and does not access any
synchronization domain, such execution domain runs as background.
Background execution domains have the lowest priority and executed only
when number of foreground execution domains is less than number of
processor cores.

## Synchronization Domain

Module domain owns a number of synchronization domains. The
synchronization domain is a piece of code and data that can be accessed
only one execution domain at a time. Synchronization domain has an
execution queue where the execution domains wait. The queue is sorted by
the deadlines so ED with earlier deadline get access first.

On the system with N processor cores, not more than N execution domains
may execute simultaneously. Nirvana uses non-preemptive multitasking.
Processor context is switching only at point when ED leaves SD or
request access to other SD. If the host OS uses preemptive multitasking,
the Nirvana core tries to simulate non-preemptive multitasking behavior.
This become possible because Nirvana threads have the priority bigger
than the usual threads in the OS. The Nirvana core has it's own
scheduler which implements the EDF (Earliest Deadline First) scheduling
algorithm.

Objects are created in the synchronization domain. Objects that reside
in the one module and have access to shared data will be created in the
one synchronization domain. *If the module does not have static data and
contains only code and constants, each object from this module will have
own synchronization domain.* This is a significant distinction.

The **stateless** objects live out of the synchronization domains.
Execution of the methods for stateless objects is not synchronized and
may be performed in parallel.
