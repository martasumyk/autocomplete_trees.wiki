Welcome to the autocomplete_trees wiki!

In this project we have implemented suffix and prefix trees.

**Prefix tree:**

* Building:

Firstly, we built prefix tree based on the insertion of each word in the tree. The first current node of each tree is always an empty string

For example, if we have word 'banana', firstly we look if in the children of current node there is letter 'b', if yes - we go deeper and do the same operations with letter 'a'. If not, we add 'b' to the list of children of our current node and then continue adding other children.

Our prefix tree support such operations: insertion of the word, compession.



* Compression:



