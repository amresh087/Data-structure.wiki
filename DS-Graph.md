# Graph

<img width="498" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/9d03fc3f-9fd3-4809-81c2-db02bc4fb51b">

**Self loop →** if one edge start and ending same vertex known as self edge

<img width="215" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/ba277b28-877b-4399-9078-bf2dbf86e374">

**Parallel edge →** If two edges starting from same vertex and ending to same edges known as parallel edge 

<img width="316" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/8b02ddb0-f5f9-43b9-8840-6488a42fb9f1">


**Adjacent vertices**

<img width="407" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/a30e7143-fc2d-423c-ba35-b7715a06ceb1">

Here A and B is adjacent

B and D is adjacent

A and C is adjacent

C and D is adjacent

C and E is adjacent

But 

A and E is not adjacent

Mean if is connected directly then it will adjacent


**Finite and Infinite Graph**

If a graph is containing fixed number of edges and vertices

<img width="431" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/7c2e3527-cc69-461a-b3f7-20d0a833931c">

If any graph is containing infinite number of edges known as infinite graph

<img width="472" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/cd391b40-b067-4802-b432-3eea7dc85282">


**Incident and degree**

If on vertex total number meeting become degree

<img width="427" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/28296e0f-1f2a-4704-93f0-4a70221f8f13">

Degree of B vertex is 3

Degree of D vertex is 3

Degree of A vertex is 2

Incident is nothing here mean on vertex B there are three Incident edge meeting

**Directed and Undirected graph**

If direction is not define on graph then it is known as Undirected mean you can traverse any direction

<img width="418" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/66178e44-7fb4-4bb4-943f-c71941f3b523">

Example : you can traverse A to B and B to A, B to D and D to B

<img width="443" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/885ea4ce-6b26-461d-9b0f-0ee54342fbcf">

If direction is  define on graph then it is known as Directed mean you can traverse any direction

Here you can traverse  A to B but not B to A


**Regular Graph**

In any graph, the number of degrees of all nodes is the same known as regular graph.

<img width="437" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/9c1f2b7d-d73b-48f3-8a31-c7c81ef25f25">


**Isolated Vertex**

Any vertex having zero degree known as isolated vertex

<img width="475" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/1d891e4a-2023-4b2d-aeaa-02e765faee9a">

Here E vertex having zero degree mean it is isolated vertex

**Pendent Vertex**

Any vertex having one degree known as pendent vertex

<img width="230" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/25d27e43-f244-47d6-b8d3-a2362956c670">

** NUll Graph**

If any graph does not containing any vertex and edge known as null graph

** Multi Graph**

<img width="398" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/9d28efc6-5d45-4530-bda7-f867abf5449b">

**Cycle Graph**

If any graph starting and ending on same vertex known as cycle graph

<img width="341" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/62c8741b-ab36-477d-9be7-0d9180efda92">

** Strongly connected graph**

<img width="219" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/f344fa23-4d81-4bfe-994e-72c5655ceca2">

Here we choose A and D mean I can visit A to D and D to A mean it is strongest connect

**Simple Graph**

<img width="379" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/8f044758-e0f0-48ad-a28e-85e0153d457f">

In any graph does not exist self loop or parallel edge know as simple graph

**Articulation point**

In graph, if there are one vertex if that vertex delete then graph become disconnected known as articulation point

<img width="146" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/81669eea-84b8-41c5-ba60-9ec3d2da4a39">


**Weighted Graph**

<img width="338" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/f6c653b4-e729-4cd8-b36f-2b71572ded64">

If in graph given some weight then known as weighted graph for example A to B weight is 7 mean may distance or time or any other

** Bridge**

In any graph, if deleting any edge then it is become disconnected graph that edge known as Bridge edge

<img width="167" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/b7ec97f9-dc9b-4082-b58d-2ee740f403a4">


# Graph representation in memory 

<img width="458" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/2f8a4aad-67e6-429f-81db-4aaf00968d9b">



Adjacent Matrix(Array Representation)

<img width="469" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/5c96e5d0-b618-452b-8f6d-e0771b54c8a9">

Now, we drawing matric check edge exit then put 1 in not then put 0 for example 
a → a=0

a → b=1

a → c=1

a → d=0

a → e=0

Here we are using 2D Array

<img width="217" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/a2b4c199-b057-48d0-9d43-21c9804d0627">

**Adjacent List (Representation)**

<img width="417" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/1b9b3eaf-cb87-412f-82cc-60e523379926">

Here we are taking one array for storing vertex and adjacent store in Linkedlist

<img width="298" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/5233b830-867d-466f-b4d3-da1948da9e26">

**Multi List (Representation)**

It is pure linked list implement

<img width="248" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/32e6a12f-8125-4f03-832b-a458eefeddae">


### Example of Graph implementation Adjacent List [Answer]()

<img width="177" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/dd22f656-6de4-4e18-9c76-d19621b7137d">

**here a array for storing vertex and adjacent store in LinkedList**

<img width="194" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/89b0c8fa-ecca-43b2-941c-db21ce444b43">

<img width="185" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/324d67f3-709f-4f68-9733-f396f878bae1">

<img width="197" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/f1cf34e3-c5df-44c4-ba79-fd4484dd07c1">

<img width="167" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/82f695b9-3405-43a6-95ae-196136d02109">














