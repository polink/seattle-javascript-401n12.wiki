https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html

#Trees

![tree](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/depthTraversal.PNG)

Traversals<br>
	1. Depth First = tree height
		a. Preorder - Root, Left, Right
		b. Inorder - Left, Root, Right
		c. Postorder - Left, Right, Root
	2. Breadth First


<image here>

Orders/Output:

	• Preorder: A, B, D, E, C, F
	• Inorder: D, B, E, A, F, C
	• Postorder: D, E, B, F, C, A

Most common way to traverse is through RECURSION!

<goes through how to pseudocode each and explains these orders in the call stack>

Breadth First

Output: A, B, C, D, E, F

Uses Queue to iterate through Tree in this way


#Binary Trees
<br>
Trees that only contain no more than 2 children. No specific sorting order. Nodes can be added wherever there is space.
<br>
Strategy is just filling "child" spots from the top down. You'll have to use breadth first traversal for this, starting from left to right.
<br>
You CAN put a node in a specific location, but you need to reference both new node and parent node.
<p>
BigO of Binary tree always O(n)<br>
BigO for binary tree node insertion using breadth first is O(w) - w is the largest width of tree.<br>

#Binary Search Trees

![BST](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/images/BinaryTree2.PNG)

Values less than root to left, values more than root to the right<br>
Searches here can be very quick, since you just compare the node you are searching for against root of tree.<br>
Best to use a while loop for BST search.

<p>BigO of insertion and search of BST is O(log n)

<p>BigO of Space for BST is O(1)

