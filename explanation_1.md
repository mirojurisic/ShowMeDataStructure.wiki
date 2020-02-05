class LRU holds capacity and data

data is implemented as a dictionary for fast access - values of the dictionary are counter of usage and value

the only function that is not O(1) is deleting an element with the lowest usage