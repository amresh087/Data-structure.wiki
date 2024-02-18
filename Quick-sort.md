<img width="148" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/a084815e-b32a-40df-aaf8-8a4ba27b2d4a">


 In quick sort is work the concept called divide and concur(recursive)

<img width="227" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/23740e38-3473-4b97-a779-a1d69a372e91">

There below term we are using

      1. pindex  --> it is an index
      2. pivotal --> we can choose any pivotal point from the array like starting point or end point or middle point 
                    or any specific point it is depend upon you. you can select any value
                    Note : if we selected start point or end point any point as pivotal for iteration 1 then all iteration should select same point
                    
      3. start --> it is an index
      4. end  --> it is an index

**Step 1**

<img width="155" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/f4c3569f-c1b0-4e53-bac9-7bca55f79e11">

**Step 2**

<img width="131" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/2b0b24e8-6b22-49bd-b727-d5b42cd03a88">


same step repletely until i<end-1

**last step** 

swap(a[p], pivotal )

### Algo

     Quick sort(A, start, end){
        if(start<end){
          pindex=partition(A, start, end);
          Quick sort(A, start, pindex-1)  
          Quick sort(A, pindex+1, end)  
        }

     }

     partition(A, start, end){
         pivot = A[end]
         pindex= start
        for i=start to end-1
         {
            if (A[i]<=pivot){
               swap(A[i],A[pindex])
                pindex++
             }

           swap(A[pindex], pivital)

         }
        return pindex;
     }


<img width="251" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/410a1d32-e2b4-42a8-b7c4-2b1c3ea46e6f">

**Explanation**

        firstly when apply quick sort then we will get pindex. then we divide array in two sub array
        Left side array become from pindex mean star to end=pindex-1
        Right side array become from pindex mean star=pindex+1 to end


**Note: while you completed first iteration then pivotal value is reach on correct position in final sorted array** 

### Time Complexity

**Best case:**  when you select median element as pivot element **Theta(nlogn)**

**Average case:**  when data is ascending and you and you are selected highest value as pivot element **O(nlogn)**

**Worst case:**   when data is descending order and you are selected minimum value as pivot **O(n2)**
      
     




###  Implementation of Quick Sort in java [Answer](https://github.com/amresh087/Data-structure/blob/master/QuickSort.java)













