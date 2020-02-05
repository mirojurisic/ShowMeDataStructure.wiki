problem 3 assumes valid input

valid input - string with length more than 2

each node holds char, freq, left, right, and code(Huffman code)
parent nodes don't hold char, only leaf nodes have char

node is traversed level by level using queues
core code is commented out:

def huffman_encoding(data):
    if len(data) <= 2:
        print("there is no point")
        exit()
    frequency = get_frequency(data) # gets frequency of each char
    frequency = build_nodes(frequency) # builds nodes by assigning char and freq values
    frequency = sorted(frequency, key=lambda x: x.freq) 
    tree = Tree()
    tree.root = building_tree(frequency) #builds tree by pairing two nodes with the lowest frequencies until only one node is left which is root node
    table = building_table(tree) # traverse the tree and sets code to each node
    encode_data = encode(data, table) # using table as a hash map for characters data are encoded
    return encode_data, table