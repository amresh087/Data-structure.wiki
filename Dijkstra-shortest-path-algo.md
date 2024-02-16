
**Single source shortest path** Mean you have single source you need to find shortest path like A to C, A to D, A to B, A to E, A to F

<img width="140" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/4d2a2bba-9bfd-46e3-9d6d-ef7c64a4fdcb">
 
**Step 1**

Initials singleSource function ==> it is saying assign source node as zero and other node will assign infinite

**Step 2**

relax function ==> It is repletely decrease an upper bound on actual shortest path weight of each vertex until the upper bound equal the shortest path weight

**Step 3**

Extract min queue function ==> Here we will take queue to store vertex then we will extract up to queue is not empty

### Finding shortest path by using Dijkstra shortest path algo

 Now, we will apply step1 mean initialize node value 

<img width="363" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/0fab7fce-2061-43ef-a47a-0e355c0a174c">

 Now, we will apply step2 mean relax function on adjacent of A

     if d[v]>d[u]+w(u, v)
          then d[u]=d[v]+w(u, v)
     d[v]>d[u]+w(u, v) 
     ∞ > 0+10
     ∞ > 10 
     d[u]=10

 So, Now B node remove infinite and put 10

<img width="148" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/8c46085e-f6ef-4f7d-922d-025b73bb1982">
 
     d[v]> d[u]+w(u, v) => ∞ >0+3  => ∞ > 3

<img width="353" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/0b8247d9-1878-429b-bd3e-e34f0829bb06">

Now, selecting next minimum weighted vertex from queue So node C is correct. Now, we need to find adjacent and apply relax function

     c to e =>  ∞ > 3+2 => ∞ >5 => d[u]=5
     c to d =>  ∞ > 3+8 => d[u]=11
     c to b => 10 > 3+ 4 => d[u]=7  now we going to replace 10 to 7

<img width="350" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/3355cf45-fbaa-4972-bcd6-880563fc7bc8">


Now, Extract min queue function selecting next minimum weighted vertex from queue So node E is correct.

Now, we need to find adjacent and apply relax function

     E to D ==> 11 > 5 + 9 => 11 > 16  Now condition is failed so relax function will not apply here

<img width="404" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/03a98083-d5a6-4ac5-abbc-4dee3a86d8e2">

     Now, we need to select minimum value then 7 mean B. So, B have multiple adjacent 

     B to C already process mean C vertex already done
     B to D => 11> 7 + 2 => d[u]=9

<img width="362" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/77cc0857-9e63-436a-9d92-766e047b893d">

      Now, Extract min queue function selecting next minimum weighted vertex  9 from queue So node D is correct.
      So D to E but E is already covered

 
