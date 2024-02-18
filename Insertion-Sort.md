## Insertion Sort

<img width="449" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/b0b698fe-fa7c-4033-aa38-1b18b4a037f0">

       1. we are starting comparison form a[1]
       2. comparing a[1]< a[0] then swap
       3. next time we will compare a[2]<a[1]  if true then swap again same time I will check a[1]<a[0] 
         if condition true then swap otherwise leave it
       4. next a[3]<a[2] if condition true then swap otherwise leave it  
          same time I will check a[2]<a[1] if condition true then swap otherwise leave it
           same time I will check a[1]<a[0] if condition true then swap otherwise leave it

## Algo

     insertion-sort(arr[],n)
     1. k=1
     2. k=1 to (n-1)
     3. set temp=arr[k]
     4. set j=k-1
     5. while temp<arr[j] && j>=0
       set a[j+1]=a[j]
         end loop
       temp= a[j+1]


### Time Complexity

**Best case:**  when data is already sorted order mean sorted and increasing order **O(n)**

 Because only iteration happened by outer loop but not  comparison condition will fail mean while loop not iterating

 **Worst case and Average case:**  when data in decreasing order **O(n2)**
      
      f(n)=  1+2+3+4.......(n-1)
      f(n)=n(n-1)/2
      f(n)=O(n2)

 Because iteration happened by outer loop but comparison condition will pass mean while loop will iterating


## Implementation of Insertion sort [Answer](https://github.com/amresh087/Data-structure/blob/master/InsertionSort.java)


## Note -> compare to bubble sort and selection sort much better is insetion sort



