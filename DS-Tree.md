# Tree

<img width="178" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/3a4de202-8e0e-4d5e-bf44-c70163def18b">

It is showing representation. But in memory it will have different types. The real time used in File structure. For example c drive is root folder inside c drive there are multiple child folder

In tree traversal are three types

## Inorder Traversal(left→root→right)

1. Traverse the left subtree, i.e., call Inorder(left->subtree)
2. Visit the root.
3. Traverse the right subtree, i.e., call Inorder(right->subtree)

**Time Complexity: O(N)**

### Preorder Traversal(root →left → right)

1. Visit the root.
2. Traverse the left subtree, i.e., call Preorder(left->subtree)
3. Traverse the right subtree, i.e., call Preorder(right->subtree)

**Time Complexity: O(N)**

## Postorder Traversal(left → right → root)

1. Traverse the left subtree, i.e., call Postorder(left->subtree)
2. Traverse the right subtree, i.e., call Postorder(right->subtree)
3. Visit the root

**Time Complexity: O(N)**

<img width="185" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/046b027a-3d57-40dc-8157-2776d5210e26">

In-order →   5,3,15,6,10,30,9,2,8

Pre-order → 10,5,3,15,6,30,2,9,8

Post-order → 5,3,6,15,9,8,2,30,10

Start form root node Short cut draw complete tree for node the every node traverse three times

First time visit go to In-order Pre-order
Second time visite go to In-order
Third time visit go to Post-order

<img width="169" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/1489e1b8-6735-4e66-af8f-16090b4ba8be">

### shortcut

<img width="230" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/5e3c07b2-7a3d-4839-ac5c-6dec7f4765a8">

1st visit : Pre-order → 10,15,3,5,6,30,2,9,8

2nd visit : In-order →  5, 3,15,6,10,30,9,2,8

3rd visit : Post-order →5,3,6,15,9,8,2,30,10

##  Example Insertion data in Tree, then display Pre-order, In-order, Post-order  [Answer](https://github.com/amresh087/Data-structure/blob/master/BinaryTreeInOrder.java)




