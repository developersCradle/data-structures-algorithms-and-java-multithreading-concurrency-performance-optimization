# Module 02: Union−Find. ✅

Union−Find.

# What I learned.

# Overview. ✅

<img 
    src="Overview_Module_02.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Read:
    - **Analysis of Algorithms** [1.4 Analysis of Algorithms](https://introcs.cs.princeton.edu/java/15inout/).
    - **Union-Find** [1.5 Case Study: Union-Find](https://algs4.cs.princeton.edu/15uf/).

# Dynamic connectivity. ✅

<img 
    src="Lecture_Subtext.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Usually we follow, such steps for algorithms! 

<img 
    src="Union_Find_Dynamic_Connectivity.jpg" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Lest start from the model of problem from **union-find**! 

> [!NOTE]  
> 📝 **Union-Find** is a **data structure** (often paired with simple algorithms for its `union(...)` and `find(..)` operations). 📝


<img 
    src="Dynamic_Connections.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Idea is to have if the idea is to connect **two objects**!
2. Can these be connected to each other!
3. There are connections, with `unions(...)`. 
4. Is **0** connected to **7**! No!
5. Is **8** connected to **9**! Yes!

- We need to support large number of operations on the **Union-Find**!

<img 
    src="Dynamic_Connectivity_Problem.gif" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Create connection `Union(5, 0)`.
2. Create connection `Union(7, 2)`.
3. Create connection`Union(6, 1)`.
4. Create connection `Union(1, 0)`.
5. Now is 0 connected 7! Yes. 

- todo korjaa

<img 
    src="Connectivity_Example.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Is there path connection from `p` to `q`! Yes there is!
    - We need efficient algorithm for this!
        - There is **two question**:
            - Is there path?
            - Find the path!

<img 
    src="Modelling_Object.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Manipulation object for applications are many!
2. Pragmatically we could just use of indexes to access the elements!

<img 
    src="Modelling_The_Connections.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Some properties, that are assumed!
    - **Reflexive**.
    - **Symmetric**.
    - **Transitive**.
2. Connected components' perspective!
    - There `{ 0 }` is **independent component** and **connected components** `{ 2, 3, 6, 7 }`!

<img 
    src="Implementing_Operations.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. `union(2, 5)` Connect the components!
2. We can see now they are in one set!

<img 
    src="Defining_The_API_For_These_Operations.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. We want design **Data Structure**, that is perfect for our **Union-Find**!
    - For these set of rules, we want our algorism be efficient as possible!

<img 
    src="Client_Example.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Client Program for illustrating Dynamic-connectivity.

# Question 02. ✅

<img 
    src="Question_02.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. **3 connected** components as in the formulated groups after the `union` operations!

# Quick find. ✅

<img 
    src="Union_Find_Dynamic_Quick_Find.jpg" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. Let's go through the **quick find**! This is the first attempt to solve **dynamic connectivity problem**!

<img 
    src="Quick_Find.PNG" 
    alt="Algorithms, Part I by Princeton University!" 
    width="700px"
/>

1. It's called **Eager**, since `union(p, q)` as soon as `p` and `q` are **merged**, Quick-Find updates `id[]`.


# Quick union. ✅

# Improvements. ✅

# Applications. ✅