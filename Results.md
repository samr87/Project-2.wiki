# Results

A comparison of results of the simulator are as follows:

## Scenario 1
The time elapsed was: 11,952 nanoseconds

## Scenario 2
The time elapsed was: 4,807 nanoseconds

The time elapsed decreased from scenario 1 because of the implementation of the memory management strategy First-Fit. As the processes come into the system they are allocated the first memory location that they fit into. This is cause the time to be faster with allocation because there is not much searching to do in order to allocate memory for a process. 

## Scenario 3
The time elapsed was: nanoseconds

## Scenario 4
The time elapsed was: nanoseconds 

## Seed Value: 12

As the memory block to allocate becomes smaller and smaller from scenarios 2, 3, 4 the amount of processes able to be completed becomes smaller. There are more runaway processes because some of them cannot fit into the block in its entirety. As memory is allocated for those that can fit, it becomes even smaller, restraining the others from being allocated. Scenarios 3 and 4 will take longer to complete because once one process is allocated in the block and it becomes smaller, the processes will have to be continuously traversed in order to find the next one that could fit into what is left.