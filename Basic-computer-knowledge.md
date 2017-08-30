### Linux Thread and Process
https://stackoverflow.com/questions/9305992/if-threads-share-the-same-pid-how-can-they-be-identified  
### Is Kernel a Process?
The Linux kernel doesn't really behave like a process at all. It doesn't get scheduled, it either runs on behalf of a process(so called process-context) or runs as a result of an interrupt or exception(so called interrupt-context).  
Linux kernel spawns kernel threads to perform some tasks, or to avoid running something on interrupt context for too long(that is what ksoftirqd thread does, avoiding excessive latencies that could lead e.g: to dropped audio...).  
Linux kernel is block of code and data layout in hardware memory to waiting for system call from userspace processes and interrupt from drivers.  
### 3 Special Processes
**idle**(pid=0) In Linux, one idle task is created for every processor; whenever there's no other process to run on that CPU, the idle task is scheduled. idle task is used for process accounting and also reduce energy consumption.  
**init**(pid=1) It is responsible for initializing the system, it is started directly by the kernel and resists signal 9. all other userspace processes are either started directly by init or by one of its child process.  
**kthreadd**(pid=2) It's a special kernel thread and is parent of all other kernel threads. kernel threads are not children of init, they are typically used to manage hardware that's why they are directly handled by the kernel and have high priority.
### Linux Bootup Process   
http://www.thegeekstuff.com/2011/02/linux-boot-process
### Linux Kernel Boot process
http://duartes.org/gustavo/blog/post/kernel-boot-process/
### Anatomy of a Program in Memory
http://duartes.org/gustavo/blog/post/anatomy-of-a-program-in-memory/
### How the Kernel Manages Your Memory
http://duartes.org/gustavo/blog/post/how-the-kernel-manages-your-memory/
### The C/C++ Compilation Process
http://faculty.cs.niu.edu/~mcmahon/CS241/Notes/compile.html