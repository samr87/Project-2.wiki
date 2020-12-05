# Simulator Functionality
We first allow for the user to enter a seed value which begins the generation of the 40 processes with a total memory of 10MB and a randomly generated service time between 10^6 and 10^12. We save the memory of the processes in an array. Once they are all generated we have a set of booleans whose values determine when the simulator begins running and ends, even further, when specific scenarios begin and stop running. Each scenario will run one at a time outputting the results as specified on the 'Results Page'.

Once the processes are generated the simulator will begin to run. In the first scenario, we use the calls malloc() and free() which allows the operating system to allocate the memory location for the processes we generated. 

As the simulator continues onto the next scenario, we have created our own my_malloc() and my_free() functions that are called within those specific scenarios. We created .h files for both my_malloc() and my_free() this way we can implement those as separate .cpp files and call them from the main when we want to allocate and deallocate memory for our processes. 

We chose to implement the memory management strategy First-Fit, which is reflected in our creation of my_malloc(). In order to complete this we passed the array containing the processes' memory along with the number of processes and another array containing the block space that can be allocated. If the memory of the process could fit into the block space then we subtract that amount from the total space available and continue to check if the following process can fit. In the end we output the order of the processes from an array. 

As the scenarios continue on, we have altered the my_malloc() block size to become smaller and smaller based on the scenario specifications. However, this also results in some runaway processes that cannot be allocated in the total block size. 

This diagram represents the classes and how they are called. Everything is run from the main project2.cpp. We created separate files for my_malloc() and my_free() which are called in the specific scenarios when necessary.

![Image of Compiler](https://github.com/sam87/Project-2/blob/main/class_diagram.png).png)
