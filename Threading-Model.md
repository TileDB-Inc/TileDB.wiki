## Overview
TileDB allocates two thread pools per context: a _compute thread pool_ and an _IO thread pool_. As the names suggest, the _compute thread pool_ is used for executing compute-bound tasks while the _IO thread pool_ is used for executing IO-bound tasks. By default, each thread pool has a _concurrency level_ equal to the number of hardware threads. For example: on a system with 12 hardware threads, both thread pools will have a _concurrency level_ of 12. The motivation for this configuration is to ensure that each hardware thread has one TileDB software thread with CPU-heavy work. We keep the TileDB software threads for IO-bound tasks in their own thread pool so that the programmer does not need to worry about overloading a single shared thread pool with IO-bound tasks that may block pending CPU-bound tasks from performing useful work while the scheduled IO-bound tasks are idle/waiting.

The default concurrency level for each thread pool can be modified with the following configuration parameters:  
`"sm.compute_concurrency_level"`  
`"sm.io_concurrency_level"`  
  
We use the term "concurrency level" so that we have the flexibility to adjust the number of allocated software threads in our thread pool implementation independent of the user configuration. At the time of writing, a concurrency level of `N` allocates `N-1` software threads.

## Thread Pool Usage

TODO

## Thread Pool Architecture
The `ThreadPool` class was designed to the following:
- Prefer throughput to latency.
- Optimize for synchronous queue-and-wait usage.
- Allow for recursive usage of a single `ThreadPool` instance within its own tasks.
- Allow for arbitrary, recursive nesting among different `ThreadPool` instances.

TODO

## Parallel Routines

TODO

[[images/todo.png]]