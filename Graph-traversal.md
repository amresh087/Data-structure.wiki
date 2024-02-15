## Graph traversal

<img width="350" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/af72317d-efc9-4f88-a026-34a7c509b3a2">

## BFS (Breadth-First Search)


In BFS, we are using Queue. Here, we will create two array
* first array called visited array it is type Boolean and it's size should be equal of number of vertex. In above diagram there 5 vertices.
* second array called parent array it is type integer and it's size should be equal of number of vertex. In above diagram there 5 vertices.
* Now, we need to create Queue by using LinkedList it will store integer
* we need to poll data from queue and store in final list

### working explanation

In Graph, we can start visiting from any node. If starting point is given then we will start from starting point.

**Step 1**

<img width="367" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/b4a253eb-61e4-447d-a3cf-606f75082e3c">

* First we will add source in queue suppose here source is 2 then we will add 2 in queue
* Second we will set true for 2 node in visited array. If any nodes are visited then here entry will be present
* Third we will set -1 for node 2 in parent array because it is starting point then there are no parent
* we will poll 2 from queue and add it in final list

**Step 2**

* Now, the next step add all adjacent of 2 in queue. So here 0,4,3 here order is not matter you can write in any order
* Inset entry as true in visited array
* Now new value will poll from queue and set this in parent array

<img width="478" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/b9f7f74a-86b8-48ea-9d2e-7b82724f311e">

Now, same step will continuous untill queue become empty

Final diagram like below

<img width="615" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/c08d82ea-9ca0-4867-a17f-3d84c243a44b">


### BFS (Breadth-First Search) implementation in java [Answer](https://github.com/amresh087/Data-structure/blob/master/BFSGraphImplement.java)






## DFS (Depth-First Search) 

<img width="488" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/d03f8aa0-d1b9-4626-a035-c0d30070ecee">


Mostly every thing is same as BFS here we are using stack then we need to perform pop operation form top of stack 



### DFS (Depth-First Search) implementation in java [Answer](https://github.com/amresh087/Data-structure/blob/master/DFSGraphImplement.java)
