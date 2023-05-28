The suffix tree is another form of trie.

Each node of a suffix tree contains the value, dictionaty with children, list of indeces on which it appears in the word or phrase and attribute to store if this node is the end of a particular word.

* Building:

1. Find all the suffixes of the word or phrase. For example, if the word is 'banana' the suffixes will be 'banana', 'anana', 'nana', 'ana', 'na', 'a' and ''.

2. Insert the word or phrase by adding each of suffixes, found in point 1, to the tree.
