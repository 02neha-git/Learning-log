
# Day 2 - Linux Processes, Threads and Process Management

## 1. What is a Process?
A process is a program that is currently running on a computer.

Example: When we open Chrome or run a Python program, a process is created.

## 2. What is PID?
PID stands for Process ID.
Every process gets a unique identification number.
Linux uses PID to identify and manage processes.

## 3. What are Multiple Processes?
Multiple processes mean many programs are running on a computer at the same time.

Example: Chrome, VS Code and Python can run as separate processes.

## 4. What is a Thread?
A thread is a unit of execution inside a process.
A process can have one or multiple threads.

## 5. What is CPU Scheduling?
CPU scheduling decides which process gets CPU time.
It helps the CPU share its time between processes.

## 6. Process Lifecycle
- New: Process is created.
- Ready: Waiting for CPU time.
- Running: Instructions are executing.
- Waiting: Waiting for an event or resource.
- Terminated: Process has finished.

## 7. Linux Commands

| Command | Meaning |
|---|---|
| ps | Shows processes in the current terminal session. |
| ps aux | Shows processes across the system. |
| top | Displays live process information. |
| q | Exits the top command. |
| sleep 300 & | Runs sleep in the background for 300 seconds. |
| ps aux \| grep sleep | Searches for sleep processes. |
| kill PID | Sends a signal to a process. |
| ps aux \| grep '[s]leep' | Checks for a running sleep process. |

## 8. Important Terms
- PID: Process ID.
- PPID: Parent Process ID.
- CPU: Executes program instructions.
- RAM: Temporary memory used by programs.
- Process: Running program.
- Thread: Unit of execution inside a process.

## 9. What I Learned Today
Today I learned about Linux processes, threads, PID and CPU scheduling.

I practised commands like ps, ps aux, top, sleep, grep and kill.

I also learned how to start a background process, find its PID and stop it.

Practical learning: I explored Linux process management.
