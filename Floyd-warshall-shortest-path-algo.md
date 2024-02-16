**All pair shortest path algo** 

    Mean you have multiple source you need to find shortest path like A to C, A to D, A to B, A to E, A to F
       C to A, C to D, C to B, C to E, C to F
       D to A,  D to B, D to E, D to F
    like for vertices we need to find shortest path

<img width="367" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/6ca04cf3-6dc6-4686-87b3-663384e4fa51">

    When you are draw the matrix then the number matrix = number of vertex +1
    D0, D1, D2, ........Dn+1
    After draw matrix D0 then we can use it as intermediate 

Here we are using matrix, In above diagram we are using direct graph suppose if between node path is not exist then we will put **infinite**

    We are drawing **D0 matrix** 1->1=0, 1->2=8, 1->3=5, 2->1=3, 2->2=0, 2->3= ∞, 3->1=∞, 3->2=2, 3->3=0

<img width="178" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/b23f7498-b94c-4bd0-9f3a-bd967f84f00f">

   We are drawing **D1 matrix** then we can use node 1 as intermediate
   1->1=0, 1->2=8, 1->3=5, 
   2->1=3, 2->2=0, 2->3 no direct path but we use 1 as intermediate so now 2->1 then 1->3 hence 3+5< ∞ now we will use 8
   3->1=∞, 3->2=2, 3->3=0

<img width="141" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/d3971ff6-7b07-48fe-a5ca-45424d4cfb4d">

       We are drawing **D2 matrix** then we can use node 1, node 2 as intermediate

<img width="170" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/be0e77bd-e52b-4d04-b9fe-bfa71489fbc9">

   We are drawing **D3 matrix** then we can use node 1, node 2 , node 3 as intermediate

<img width="130" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/47beabfb-c460-4d9a-8e2b-a77a4f6d0fcb">


We can also maintain pie matrix for parent mean which node we are use as parent node. In below exapmle

<img width="522" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/365d18ea-726a-4ddf-a8c1-2a5d59305603">


## Algo

<img width="514" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/55c31aae-a8d9-46f6-b41a-c9bca92aa897">





