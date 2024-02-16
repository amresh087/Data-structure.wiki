## Shortest path Algorithem

<img width="375" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/6c982a5e-f5af-4fe7-bd16-5a57cc1aef5d">


### Relex

**It is repletely decrease an upper bound on actual shortest path weight of each vertex until the upper bound equal the shortest path weight** 

<img width="456" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/d9f3e2ce-2729-410c-8172-13e6014df182">

      Relax(u, v, w)
        if d[v]>d[u]+w(u, v)
        then d[u]<--d[v]+w(u, v)
        pie[v]<--u
        where d =distance
        pie = parent
        d[v]= distance of node v from source
        w(u, v) = from u to v going path distance 
        d[v]=11
        d[u]=5
        d[w]=3

       if d[v]>d[u]+w(u,v) => 11>8+3 
       then d[u]<--d[v]+w(u,v) => d[v]=5+3 => d[v]=8
       pie[v]=u => parent[v]=u






Suppose for when try to reach **u** then shortest path is **5** and reach to **v** then shortest path is **11** and between u and v distance is **3** 
mean 


**Finding shortest path we have two algo**

## Dijkstra shortest path algo (Single source shortest path)

**Single source shortest path** Mean you have single source you need to find shortest path like A to C, A to D, A to B, A to E, A to F

## Floyd warshall shortest path algo (All pair shortest path algo)

**All pair shortest path algo** 

Mean you have multiple source you need to find shortest path like A to C, A to D, A to B, A to E, A to F

 C to A, C to D, C to B, C to E, C to F

 D to A,  D to B, D to E, D to F

like for vertices we need to find shortest path





