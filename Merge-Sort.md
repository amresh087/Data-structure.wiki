## Merge Sort



### Divide-and-conquer Approach

This approach is saying if you have problem statement then you need to divide into sub problem until when the problem is not possible to divide it


<img width="240" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/f199d2bd-cd80-4de6-bc61-26b7ab28ad63">


Here are sub problem is undependably each other in divide and conquer that is main diff between divide and conquer



<img width="400" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/88107423-4555-41ad-ac12-f92a80d99cd1">


Now we going to apply Divide-and-conquer Approach

Now in merge sort having some term like mid, start, end

In algo firstly, we are checking if start<end yes this condition is true

<img width="371" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/46fd3519-4952-413a-855c-a668262dd54a">

It is calling **merge_sort(arr, start, mid)** in recursive 

<img width="362" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/adb03814-c49b-41d3-ab29-6ad25827fb4b">

It is calling **merge_sort(arr,start,mid)** in recursive 

<img width="401" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/30d87187-5ca4-4530-a4b7-48b7462d0328">

It is calling **merge_sort(arr,start,mid)** in recursive but condition **false**

then it will execute next line. In next line call **merge_sort(arr,mid+1,end)**

<img width="386" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/e9025b67-db07-4436-9f33-28c8a0dc8470">

It is calling in recursive but **merge_sort(arr, start, mid)** and **merge_sort(arr, mid+1, end)** false

then it will call **merge_sort(arr, start, mid, end)** Now merge function will merge two subarray in sorted order

<img width="382" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/5a08049c-6890-45ef-9d14-430808974dcc">


Same like all data will sort

<img width="617" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/54ba83f1-b3f3-4625-9865-0d5ea27f24c8">


### Explanation of code 

<img width="593" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/31906410-6718-423e-8e74-6dd68b7f6520">


While implement logic for merge method then we are comparing left array element with right array element. In both which is lesser put it k array

     if(left_array[i]<=right_array[j])
     {
        arr[k]=left_array[i];
        k++;
        i++
     }else
      {
        arr[k]=right_array[j];
        k++;
        j++
      }

IN above code there is one situation come where either i is reach end of left_array but j is not reach end of right_array or j is reach end of right_array but i is not reach end of left_array.

That time we have one element or more are remaining to compassion in left array with right array but right array there are no element present for comparison vice-versa


So we need to add write below code

      while(i<l)
       {
          arr[k]=left_array[i];
          i++;
          k++;
       }

       while(j<r)
       {
         arr[k]=right_array[j];
         j++;
         k++;
       }




### Time Complexity

Here, we going to find time Complexity. In this algo there are three method

1. **mergeSort( arr,start,mid)** : this method is apply on left_array mean half array so for this method time Complexity **n/2**
2. **mergeSort( arr,mid+1,end)** : this method is apply on right_array mean half array so for this method time Complexity **n/2**
3. **merge(arr,start,mid,end)**  : this method is apply on full array for this method time Complexity **n**

Now, combined T(n), T(n/2), T(n/2) then it will become O(nlog n)



**Best case:**  **O(nlogn)**

**Average case:**  **O(nlogn)**

**Worst case:**  **O(nlogn)**



### Implementation of Merge Sort in java? [Answer](https://github.com/amresh087/Data-structure/blob/master/MergeSort.java)






  

