# Welcome to the Project-2 Wiki!
By Karly DiSanto and Samantha Roberts

## Overview:
This project entails creating a scheduling simulator. However, it focuses on assigning processes to a processor only if the memory is available. The general information of the project is as follows:

There are four processors all 3GHz and 10 MB of memory. We will have to schedule 40 processes using FIFO scheduling according to requirements of different scenarios. For each processes, the service time will be generated at random and the memory requirements for each process will also be generated at random, however the total amount of memory across all 40 processes will sum to 10 MB (10,000 KB), and each process is at least 1 KB. 

There are four scenarios when scheduling the processes to the processors and they are outlined below:

1. The operating system handles the allocation for the 10MB from the processors. This scenario will use malloc() and free() to dynamically allocate and deallocate the memory for the processes generated.


2. The second scenario requires the implementation of a memory management strategy. We chose to do First-Fit (more information on that strategy on the Memory Management page). We then create functions called my_malloc() and my_free() which allocate and deallocate memory from the contagious 10MB. Therefore, we need to keep track of allocated memory and holes to allocate memory appropriately and efficiently to the processes.

3. This scenario involves the use of the same memory management strategy from scenario 2, except that the system only has 5MB of memory. 
If a process arrives but cannot be loaded into memory it should be placed in a separate queue to wait until memory becomes available. Further, if a process requires more memory than the total system memory, then it is rejected.

4. This scenario is a repeat of scenario 3, except now the system only has 1MB.

The total realtime will be kept in nanoseconds for each scenario (when the first process enters until the last process completes).
