### Bubble Sort

In this sorting, we are each element comparing with its adjacent and if first element is greater than second element then swap

     The number of pass equal n-1
     First pass highest greater value reach in last
     Second pass second greater value reach in second last
     Third pass thirds greater value reach in third last

### Algo

     bubble(data, N)
     1. Repeat step 2 and 3 for k=1 to N-1
     2. Set ptr=1
     3. repeat while ptr<=N-K
     4.    a. if data[ptr]> data[ptr+1] then interchange data
         b. ptr=ptr+1
     5. exit

### Time Complexity
        
        pass 1 total comparison n-1 , pass 2 total comparison n-2, pass 3 total comparison n-3  


       f(n)=(n-1)+(n-2)+(n-3)+............+(n-k)+3+2+1
       f(n)=n(n-1)/2
       f(n)=O(n2)

In best case as well as worst case O(n square)

**Worst case** -> when data is in descending order 

**Best case** -> when data is in ascending order

### Note- if you have large data then selection sort is not good


### Bubble sort java implementation [Answer](https://github.com/amresh087/Data-structure/blob/master/BubbleSort.java)



   


