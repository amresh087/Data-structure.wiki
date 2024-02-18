## Insertion Sort

<img width="505" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/065d9a3f-c220-47c5-a722-be631204cdb5">


       1. In Insertion Sort, first we are pick smallest number from unsorted array then swap it 
         from first index element
       2. Again pick smallest element from unsorted array then swap it from second index element
       3. Again pick smallest element from unsorted array then swap it from thirds index element
          .
          .
          .


### Time Complexity
        
        pass 1 total comparison n-1 , pass 2 total comparison n-2, pass 3 total comparison n-3  

       f(n)=(n-1)+(n-2)+(n-3)+............+(n-k)+3+2+1
       f(n)=n(n-1)/2
       f(n)=O(n2)

In best case as well as worst case O(n square)

**Worst case** -> when data is in descending order 

**Best case** -> when data is in ascending order

### Note- if you have large data then selection sort is not good. We can apply it if less data

### Implementation of interstation in java [Answer](https://github.com/amresh087/Data-structure/blob/master/SelectionSort.java)