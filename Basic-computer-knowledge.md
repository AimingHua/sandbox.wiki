### Is kernel a process?
The Linux kernel doesn't really behave like a process at all. It doesn't get scheduled, it either runs on behalf of a process(so called process-context) or runs as a result of an interrupt or exception(so called interrupt-context).  
Linux kernel spawns kernel threads to perform some tasks, or to avoid running something on interrupt context for too long(that is what ksoftirqd thread does, avoiding excessive latencies that could lead e.g: to dropped audio...)
### 3 special process
**idle**(pid=0) In Linux, one idle task is created for every processor; whenever there's no other process to run on that CPU, the idle task is scheduled. idle task is used for process accounting and also reduce energy consumption.  
**init**(pid=1) It is responsible for initializing the system, it is started directly by the kernel and resists signal 9. all other userspace processes are either started directly by init or by one of its child process.  
**kthreadd**(pid=2) 