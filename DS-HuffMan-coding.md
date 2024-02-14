## HuffMan coding

It is used for compressing data. There are two type

1. Fixed length
2. Variable length

Now variable length

Support you have a.text file. It is containing below character

**Asa fdgt hyuk yuj vgf eevshj fdghvgnhn fdwwccvmjh fgh b**

### BY using fixed length

<img width="406" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/b69facae-2794-45a9-9472-e91acc8db661">

### By Using variable length

<img width="233" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/dfe81d5b-88c3-468a-9fda-f33997ce9028">

Now, we need to use binary tree

**Step1 **

Arrange the frequency as decreasing order

<img width="182" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/00f461bc-d774-4183-8f89-d93ac59b844d">


**Step2** 

Now we need to combine the last two to build a binary tree.  Left node should less than right node and root is addition of left frequency + right frequency

<img width="212" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/25381b79-d00f-424b-bd82-28836949c3b9">

**Step3**

Now, we need to draw binary tree of last two node

<img width="191" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/ceadcfce-5fad-44d7-b081-2037078c919d">

Now it is not in decreasing order

<img width="121" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/9a6b8d61-dc7e-4254-a3d2-ca6e4d5cc6c8">

Now we will create another tree for last two node

**Step 4**

<img width="250" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/cbf35f9a-a748-4b2b-a3a6-67ee780e0ff8">

**Step 5**

<img width="277" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/9bf85ab9-f27e-4b42-a306-defafa0280fb">

**Step 6**

<img width="230" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/4f91dd29-623d-4c1c-8c6c-0bc91594bc5c">

Now, the final binary tree is created. So we can find code. We will assign 0 for the left edge and 1 for the right edge.

Now, we will start from root node and go to particular node then find path it become code

<img width="178" alt="image" src="https://github.com/amresh087/Data-structure/assets/14867564/ed0e12ca-64f4-48e3-b7f5-a21496d3a680">

Now we can calculate total bit of memory it will take

For a→ 3→ 00(two digit) 

a → 3*2=6

b → 5*2=10

c→ 5*2=10

d→ 3*3=9

f→ 1*4=4

l→ 2*4=8

total→6+10+10+9+4+8=47 bit


### example HuffMan encoding and decoding [Answer](https://github.com/amresh087/Data-structure/blob/master/Huffman.java)







