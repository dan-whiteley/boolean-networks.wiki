### trees.py

If given a list of states and how they evolve, this will draw as many trees as is needed to cover all states.

Eg, input [4,2,1,2] means state 1 goes to 4, 2 goes to 2, 3 goes to 1, and 4 goes to 2.

This is useful because the success of a network is judged by if one initial state ends up in a desirable end state, but by visualising the space of all possible 1024 states for one network you can see how stable it is under small changes.

Example output:
All states converging on desired anterior state with network 1264266...

![](https://github.com/dan-whiteley/boolean-networks/blob/master/images/1264266-2.png)
