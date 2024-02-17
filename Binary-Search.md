## Binary Search

<img width="352" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/2505e591-60fc-4e01-ae63-1e04cc06abfa">


    In Linear Time complexity O(n)
    In Binary Search Time complexity O(log base2 n)

<img width="170" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/bdb1a638-4a99-41dd-a430-a321c5362945">


> When you will go for apply Binary Search then data should to in sorted order. 
> If data is not sorted order then we need to apply sorting then apply binary search

<img width="391" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/0e9f30e8-a75b-49a0-8ae4-d42f065e2693">


Here we are using below term 
1. beg 
2. end
3. mid

All above term is denoted array index

     mid=(beg + end)/2
     Suppose beg =0, end=10 => mid=(0+10)/2 => mid=5
     Suppose beg =0, end=11 => mid=(0+11)/2 => mid=5.5 if mid is coming in decimal then we are applying floor function

**Floor Function** -> mean it will lower value 5.5 lower value =5

**Sealing Function** -> mean it will upper value 5.5 lower value =6

### Algo of Binary Search

**Step 1**  mid=(beg + end)/2

**Step 2** if a[mid]==item return 

**Step 3** if item > a[mid] then beg=mid+1 go to step 1

**Step 4** if item < a[mid] then end=mid-1 go to step 1

### Time complexity Explanation 

<img width="295" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/9e6fa1bb-6008-4a0d-bcf8-db4f7145f7ae">



### Implementation of Binary Search in java [Answer](https://github.com/amresh087/Data-structure/blob/master/BinarySearch.java)

 