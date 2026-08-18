# Lab Report - Operating Systems

## 1. Shell

**Question:** Build a simple Unix shell that reads user commands and executes them, supporting foreground/background execution (`&`), the `cd` and `exit` commands, Ctrl+C handling, and serial (`&&`) / parallel (`&&&`) execution of multiple commands.

**Solution:** Solved using `fork`, `exec`, and `wait`/`waitpid` for process management, `chdir` for `cd`, custom `SIGINT` handling with `signal`/`sigaction`, and process groups (`setpgid`) to isolate background processes from Ctrl+C.

## 2. IPC

**Question:** Implement inter-process communication using POSIX shared memory (producer-consumer), Unix domain sockets (file transfer), and signals (bitstring transfer), and extend the shell to support pipes.

**Solution:** Solved using `mmap`-based shared memory with synchronization, Unix domain sockets for streaming file data, `kill`/custom signal handlers for signal-based transfer, and `pipe`/`dup2` for shell pipes.

## 3. Dynamic memory management

**Question:** Implement a custom memory allocator (`init_alloc`, `alloc`, `dealloc`, `cleanup`) over a fixed 4KB `mmap`-ed page with chunk splitting/merging, and an expandable version that maps additional pages on demand.

**Solution:** Solved using `mmap`/`munmap` for OS-level page management, with an internal free-list data structure to track, split, and merge chunks without embedding metadata in the mapped page.

## 4. Pthreads synchronization

**Question:** Use pthreads to speed up a Goldbach-conjecture computation, implement a master-worker thread pool with a bounded buffer, reader-writer locks (reader/writer preference), and semaphores built from mutexes and condition variables.

**Solution:** Solved using `pthread_create`/`pthread_join` for parallelism, and `pthread_mutex`/`pthread_cond` for synchronization across all four parts (thread pool buffer, reader-writer locks, and custom semaphores).
