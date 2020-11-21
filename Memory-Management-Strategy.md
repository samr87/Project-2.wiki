# Memory Management Strategy

## First Fit Memory Allocation:

     First-Fit is a dynamic memory allocation strategy used to address the question of how to handle a process of a particular size when you have holes of varying sizes in the memory. Holes are blocks of memory that have not yet been or are not currently allocated to some process.

     First-Fit is a dynamic memory allocation strategy used to address the question of how to handle a process of a particular size when you have holes of varying sizes in the memory. Holes are blocks of memory that have not yet been or are not currently allocated to some process.
     When a process comes through needing to be assigned to memory, the system then searches through the blocks of memory to find a hole big enough to fit the process into. This is where Memory Management Strategies (MMS) come in. MMSs are different techniques for finding the most optimal way to assign memory to processes.

     We’ve chosen to use the First-Fit method of memory allocation for this project. First-fit is exactly what it sounds like: the program starts at the top of the memory and traverses the list of available holes. The first hole it finds that is big enough for the process then gets allocated to that process.

     A downside to this is that you can end up with a lot of fragmentation at the top of the memory, while the bottom remains untouched. Every time the system selects a hole that is bigger than what it needs for the process, it experiences internal fragmentation. If this happens enough times, the system will start to experience external fragmentation; that is, there will be a lot of holes in memory, and there may be enough space among them to allocate processes, but the space is not contiguous and therefore a large enough hole for the process may not exist. 

     But an upside is that you don’t have to search the entire list every time, because it is using the very first hole it finds that is big enough to fit the process in. So in the end, First-fit may save time and processing power.
