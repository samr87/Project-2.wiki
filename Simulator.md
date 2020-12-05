# Simulator Functionality
We first allow for the user to enter a seed value which begins the generation of the 40 processes with a total memory of 10MB and a randomly generated service time between 10^6 and 10^12. Once they are all generated we have a set of booleans whose values determine when the simulator begins running and ends, even further, when specific scenarios begin and stop running. Each scenario will run one at a time outputting the results as specified on the 'Results Page'.

We saved the memory of the processes in an array 