# Module 02: Union−Find. ✅

Union−Find.

# What I learned.

# Overview. ✅

<div 
align="center">
    <img 
        src="Overview_Module_02.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Read:
    - **Analysis of Algorithms** [1.4 Analysis of Algorithms](https://introcs.cs.princeton.edu/java/15inout/).
    - **Union-Find** [1.5 Case Study: Union-Find](https://algs4.cs.princeton.edu/15uf/).

# Dynamic connectivity. ✅

<div 
align="center">
    <img 
        src="Lecture_Subtext.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Usually we follow, such steps for algorithms to figure out the steps!! 

<div align="center">
    <img 
        src="Union_Find_Dynamic_Connectivity_Intro.jpg" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Lest start from the model of problem from **union-find**! 

> [!NOTE]
>  
> 📝 **Union-Find** is a **data structure** (often paired with simple algorithms for its `union(...)` and `find(..)` operations). 📝

<div 
align="center">
    <img 
        src="Dynamic_Connections.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>


1. Idea is to have if the idea is to connect **two objects**!
2. Can these be connected to each other!
3. There are connections, with `unions(...)`. 
4. Is **0** connected to **7**! No!
5. Is **8** connected to **9**! Yes!

- We need to support large number of operations on the **Union-Find**!

<div 
align="center">
    <img 
        src="Dynamic_Connectivity_Problem.gif" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>


1. Create connection `Union(5, 0)`.
2. Create connection `Union(7, 2)`.
3. Create connection`Union(6, 1)`.
4. Create connection `Union(1, 0)`.
5. Now is 0 connected 7! Yes. 

- todo korjaa


<div 
align="center">
    <img 
        src="Connectivity_Example.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Is there path connection from `p` to `q`! Yes there is!
    - We need efficient algorithm for this!
        - There is **two question**:
            - Is there path?
            - Find the path!

<div 
align="center">
    <img 
        src="Modelling_Object.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Manipulation object for applications are many!
2. Pragmatically we could just use of indexes to access the elements!

<div 
align="center">
    <img 
        src="Modelling_The_Connections.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Some properties, that are assumed!
    - **Reflexive**.
    - **Symmetric**.
    - **Transitive**.
2. Connected components' perspective!
    - There `{ 0 }` is **independent component** and **connected components** `{ 2, 3, 6, 7 }`!

<div 
align="center">
    <img 
        src="Implementing_Operations.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. `union(2, 5)` Connect the components!
2. We can see now they are in one set!

<div 
align="center">
    <img 
        src="Defining_The_API_For_These_Operations.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. We want design **Data Structure**, that is perfect for our **Union-Find**!
    - For these set of rules, we want our algorism be efficient as possible!

<div 
align="center">
    <img 
        src="Client_Example.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Client Program for illustrating Dynamic-connectivity.

<details>
<summary 
id="Question_Dynamic_Connectivity?trk=public_profile_see-credential"
open="true"/> <b>Question: Dynamic Connectivity!</b> </summary>

<div 
align="center">
    <img 
        src="Question_Dynamic_Connectivity.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. **3 connected** components as in the formulated groups after the `union` operations!

</details>

# Quick find. ✅

<div 
align="center">
    <img 
        src="Union_Find_Quick_Find_Intro.jpg" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Let's go through the **quick find**! This is the first attempt to solve **dynamic connectivity problem**!

<div 
align="center">
    <img 
        src="Quick_Find.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. It's called **Eager**, since `union(p, q)` as soon as `p` and `q` are **merged**, Quick-Find updates `id[]`.
2. The Interpretation process:
    - If value in the arrays is the **same** = it they are connected.
        - Example ` { 0, 5, 6 } `

<div 
align="center">
    <img 
        src="Quick_Find_Second.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. We have the following logic for the `find(...)`. 
    - If the entries are the same, therefore components **are connected**!
        - Example in the slide: `id[6] = 0` and `id[1] = 1`, so `6` and `1` are **not connected**.
2. We have the following logic for the `Union(...)`. 
    - Merges the components containing `p` and `q` by scanning `id[]` and **changing every entry equal** to `id[p]` to `id[q]`.
3. One difficult in comes, if there are multiple **same fields**!

- Lest go thought demo for quick-find:
    <div
    align="center"/>
        <img 
            src="Different_Operation_On_The_Quick_Find.gif" 
            alt="Algorithms, Part I by Princeton University!" 
            width="700px"
        />
    </div>
1. `Union(4,3)` We choose other number, now its **3**, both numbers will be **3**.
2. `Union(3,8)` We choose other number, now its **8**, both numbers will be **8**.
3. `Union(6,5)` We choose other number, now its **5**, both numbers will be **5**.
4. `Union(9,4)` We choose other number, now its **8**, both numbers will be **8**.
5. `Union(2,1)` We choose other number, now its **1**, both numbers will be **1**.
6. `Connected(8,9)` They are **already connected**! Will return `true`!
7. `Connected(5,0)` They are **not connected**! Will return `false`!
8. `Union(5,0)` We choose other number, now its **0**, both numbers will be **0**. Also connected values will be **0**!

<div 
align="center">
    <img 
        src="Quick_Find_Implementation_Java_Example.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. **Constructor**!
2. **Connected** method to check.
3. **Union** method, changes the `id[q]`.

- Its good algorithm for now, to proceed with the course:

<div 
align="center">
    <img 
        src="Quick_Find_Too_Slow.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. It takes for **single operation**, $N$, which is **Linear Time**. Where it is the **number of objects** (elements) in the data structure.
2. It takes for **single operation**, $O(1)$, which is **Constant Time**.
3. It takes for **sequence of operation** $N^2$, which is **Quadratic Time** for **Union(...)**.
    -  This time is **too expensive**!
        - Since, for **sequence of operations**: $$N \text{ calls} \times N \text{ array accesses per call} = N^2 \text{ array accesses}$$

<div 
align="center">
    <img 
        src="Quadratic_Algorithms_Do_Not_Scale.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. So faster hardware can't keep up with a quadratic algorithm as problems scale up; you actually need a better algorithm.

# Quick union. ✅

<div 
align="center">
    <img 
        src="Union_Find_Quick_Union_Intro.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. So, the **quick find** was **problematic** for **huge problem**!

<div 
align="center">
    <img 
        src="Quick_Union_Lazy_Approach.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. We can try **Quick-union**!
    - We avoid work, till when we have to!
2. We change the view, into this tree structure!
    - `2.1` Elements have connections!

<details>
<summary 
id="Question_Quick_Union.PNG?trk=public_profile_see-credential"
open="true"/> <b> Question: Quick Union!</b> </summary>

<div 
align="center">
    <img 
        src="Question_Quick_Union.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px" 
    />
</div>

1. Root of **3**: $3 \to \text{id}[3] = 5 \to \text{id}[5] = 2 \to \text{id}[2] = 6 \to \text{id}[6] = 6$ (root is **6**)
Root of **7**: $7 \to \text{id}[7] = 1 \to \text{id}[1] = 9 \to \text{id}[9] = 5 \to \text{id}[5] = 2 \to \text{id}[2] = 6 \to \text{id}[6] = 6$ (root is **6**)
</details>

<div 
align="center">
    <img 
        src="Quick_Union_Lazy_Approach_Second.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. **Find** is easy to check, if **two values** are in same tree structure!
    - Checking will be checking one tree value at the time!
2. **Union** is easy, we will be setting `p`'s **root** to `q`'s **root**!
    - This is called **quick union**, since to **merge two** tree structures is to changes one value!

<div 
align="center">
    <img 
        src="Quick_Union_Demo.gif" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. `union(4,3)` We take **root of** **first item** to make it **child of** the **second item**!
2. `union(3,8)` We take **root of** **first item** to make it **child of** the **second item**!  
3. `union(6,5)` We take **root of** **first item** to make it **child of** the **second item**!
4. `union(9,4)` We take **root of** **first item** to make it **child of** the **second item**!
5. `union(2,1)` We take **root of** **first item** to make it **child of** the **second item**!
6. `connected(8,9)` We check if **8** and **9** are connected! **True**!
7. `connected(5,4)` We check if **5** and **4** are connected! **False**!
8. `union(5,0)` We take **root of** **first item** to make it **child of** the **second item**!
9. `union(7,2)` We take **root of** **first item** to make it **child of** the **second item**!
10. `union(6,1)` We take **root of** **first item** to make it **child of** the **second item**!
11. `union(7,3)` We take **root of** **first item** to make it **child of** the **second item**!

<div 
align="center">
    <img 
        src="Quick_Union_Implementation_Java_Example.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Constructor is the same!
2. Find the root!
3. Connected to check!
4. Union method, changes the roots!

<div 
align="center">
    <img 
        src="Quick_Union_Also_Slow.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Tree are flat in this!
2. Find can be expensive, since the **tree grows**
    - Linking roots **can build tall chains**!


<details>
<summary 
id="Question_Second_Quick_Union.PNG?trk=public_profile_see-credential"
open="true"/> <b> Question Second: Quick Union!</b> </summary>

<div 
align="center">
    <img 
        src="Question_Second_Quick_Union.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px" 
    />
</div>

1. See the slide 27!

</details>

# Quick-Union Improvements. ✅

<div 
align="center">
    <img 
        src="Union_Find_Improvements_Intro.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. We start to deal with huge data, that previous algorithms does not help to solve!

<div 
align="center">
    <img 
        src="Weighted_Quick_Union.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. When merger, the **smaller tree** gets attached to **bigger tree**.

<div 
align="center">
    <img 
        src="Weighted_Quick_Union_Demo.gif" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. `union(4, 3)`, merging **4** to **3**. Smaller tree gets merged to bigger tree!  
2. `union(3, 8)`, merging **3** to **8**. Smaller tree gets merged to bigger tree!
3. `union(6, 5)`, merging **6** to **5**. Smaller tree gets merged to bigger tree!
4. `union(9, 4)`, merging **9** to **4**. Smaller tree gets merged to bigger tree!
5. `union(2, 1)`, merging **2** to **1**. Smaller tree gets merged to bigger tree!
6. `union(5, 0)`, merging **5** to **0**. Smaller tree gets merged to bigger tree!
7. `union(7, 2)`, merging **7** to **2**. Smaller tree gets merged to bigger tree!
8. `union(6, 1)`, merging **2** to **1**. They are equal size of trees!
9. `union(7, 3)`, merging **7** to **3**. Smaller tree gets merged to bigger tree!
    - Now we have tree, where no come back! todo

<div 
align="center">
    <img 
        src="Example_Of_Trees.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. Quick-Union tree has much more **length** from **root to head** of some tree! 
2. **Weighed algorithm** is tree is distributed much more stable! 

<div 
align="center">
    <img 
        src="Weighted_Quick_Java_Implementation.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

<br>

<div 
align="center">
    <img 
        src="Weighted_Quick_Java_Analysis.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. We can see that example of $\lg N$
2. We can see that it can still grow, just very slowly, example below:
    - $N = 10$: max depth is $3$ ($\lg 10 \approx 3.32$).
    - $N = 20$: max depth is $4$ ($\lg 20 \approx 4.32$).
    - $N = 40$: max depth is $5$ ($\lg 40 \approx 5.32$).
    - $N = 1{,}000{,}000$: max depth is $19$ ($\lg 1{,}000{,}000 \approx 19.93$).

    <div 
    align="center">
        <img 
            src="O_Log_N_Example.PNG" 
            alt="Algorithms, Part I by Princeton University!" 
            width="600px"
        />
    </div>
        1. We can see the <b>growt</b> of the $\lg N$, thats not huge!

3. **Depth**: how many parent links (steps) you must follow to walk from $x$ up to the root of its tree.

<div 
align="center">
    <img 
        src="Weighted_Quick_Java_Analysis_Second.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

<br>

<div 
align="center">
    <img 
        src="Weighted_Quick_Java_Implementation_Third.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. We can see those `union` and `connected` are quite scalable! Table below, to refresh:
    <div align="center">
        <img 
            src="N_And_Log_N_Comarison.PNG" 
            alt="Algorithms, Part I by Princeton University!" 
            width="600px"
        />
    </div>
2. We can improve this even further! We can use **path compression**!

<div align="center">
        <img 
            src="Improvement_Path_Compression.PNG" 
            alt="Algorithms, Part I by Princeton University!" 
            width="600px"
        />
</div>

1. After finding the **root of a node**, path compression updates each visited node along that **path to point** directly to the root

<div align="center">
        <img 
            src="Flattening_The_Tree_To_The_Root.gif" 
            alt="Algorithms, Part I by Princeton University!" 
            width="600px"
        />
</div>

1. Every node points to the root in the path! This brings extra cost to flatten the root up!

<div align="center">
        <img 
            src="Path_Compression_Java_Implementation.PNG" 
            alt="Algorithms, Part I by Princeton University!" 
            width="600px"
        />
</div>

1. One line code, we can **almost** flatten the tree!

<div align="center">
        <img 
            src="Analysis_Of_Algorithm.PNG" 
            alt="Algorithms, Part I by Princeton University!" 
            width="600px"
        />
</div>

1. This was analyzed quite early on!
    - **WQUPC** (**W**eighted **q**uick-**u**nion and **p**ath **c**ompression)!
2. Any sequence of $M$ union or find operations on $N$ objects. $c(N + M \lg^* N)$

> [!NOTE]
>  
> 📝 For any real-world input size, $\lg^* N \le 5$ (and even less than 5 for any $N < 2^{65536}$). 📝


# Applications. ✅

<div 
align="center">
    <img 
        src="Union_Find_Applications_Intro.PNG" 
        alt="Algorithms, Part I by Princeton University!" 
        width="700px"
    />
</div>

1. 
