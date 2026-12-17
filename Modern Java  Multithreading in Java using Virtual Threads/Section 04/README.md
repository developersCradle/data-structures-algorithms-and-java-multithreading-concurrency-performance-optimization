# Chapter 04 - Getting Started with Virtual Threads. ✅

Getting Started with Virtual Threads.

# What I learned.

# Introduction to Virtual Threads. ✅

<div align="center">
    <img 
    src="Virtual_Threads.PNG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. From Java 21!
2. These qualities of the **Virtual Threads**
    - They are cheap to create and maintain!

<div align="center">
    <img 
    src="Virtual_Thread_Comparison.PNG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!" 
    width="600"/>
</div>

1. The **Platform Thread** is **1-to-1** to the **Kernel Threads**!
2. **Virtual Threads** are not connected to the **Kernel Thread**!
    - Multiple **Virtual Threads** can be mapped to the **one Carrier Thread**! 
3. **Virtual Threads** are executed, by the **Carrier Threads**!
    - These have **1-to-1** to the **Kernel Thread**!

- We are exploring the **Virtual Threads**:

````Java
package com.modernjava.virtualthreads;

import com.modernjava.threads.ExploreThreads;
import com.modernjava.threads.HelloWorldThreads;
import com.modernjava.util.CommonUtil;

import static com.modernjava.util.LoggerUtil.log;

public class ExploreVirtualThreads {

    public static void doSomeWork() {
        log("started doSomeWork");
        CommonUtil.sleep(1000);
        log("finished doSomeWork");
    }

    public static void main(String[] args) {

        var thread1 = Thread.ofVirtual().name("T1");
        var thread2 = Thread.ofVirtual().name("T2");

        thread1.start(() -> {
            log("Run task 1 in the background!");
        });

        thread2.start(() -> {
            ExploreVirtualThreads.doSomeWork();
        });

        log("Program Completed!");
    }
}
````

- We can see the **Virtual Threads** in action!

<div align="center">
    <img 
    src="Ammount_Of_Huge_Threads_Executed.gif"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

- We can see the name of the **Virtual Threads**:

<div align="center">
    <img 
    src="Virtual_Thread_Logging.PNG"  
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. Notice the `VirtualThread` name, not the `Thread`!

<details>
<summary 
id="Code_Virtaul_Threads"
 open="true"> <b>Code for the Virtual Threads!</b> </summary>
 
 #### ExploreVirtualThreads.java

````Java
package com.modernjava.virtualthreads;

import com.modernjava.threads.ExploreThreads;
import com.modernjava.threads.HelloWorldThreads;
import com.modernjava.util.CommonUtil;

import static com.modernjava.util.LoggerUtil.log;

public class ExploreVirtualThreads {

    public static void doSomeWork() {
        log("started doSomeWork");
        CommonUtil.sleep(1000);
        log("finished doSomeWork");
    }

    public static void main(String[] args) {

        var thread1 = Thread.ofVirtual().name("T1");
        var thread2 = Thread.ofVirtual().name("T2");

        thread1.start(() -> {
            log("Run task 1 in the background!");
        });

        thread2.start(() -> {
            ExploreVirtualThreads.doSomeWork();
        });

        log("Program Completed!");
    }
}
````

#### ExploreVirtualThreads.java

````Java
package com.modernjava.virtualthreads;

import com.modernjava.threads.ExploreThreads;
import com.modernjava.threads.HelloWorldThreads;
import com.modernjava.util.CommonUtil;

import static com.modernjava.util.LoggerUtil.log;

public class ExploreVirtualThreads {

    public static void doSomeWork() {
        log("started doSomeWork");
        CommonUtil.sleep(1000);
        log("finished doSomeWork");
    }

    public static void main(String[] args) {

        var thread1 = Thread.ofVirtual().name("T1");
        var thread2 = Thread.ofVirtual().name("T2");

        thread1.start(() -> {
            log("Run task 1 in the background!");
        });

        thread2.start(() -> {
            ExploreVirtualThreads.doSomeWork();
        });

        log("Program Completed!");
    }
}
````

</details>

# Virtual Threads Scalability - Lets Launch 1 million threads. ✅

- **Virtual Threads** are more scalable than the **Platform Threads**!
    - We will be launching 1 million of threads!

#### MaxVirtualThreads.java

````Java
package com.modernjava.virtualthreads;


import com.modernjava.util.CommonUtil;

import java.util.concurrent.atomic.AtomicInteger;
import java.util.stream.IntStream;

import static com.modernjava.util.LoggerUtil.log;

public class MaxVirtualThreads {

    static AtomicInteger atomicInteger = new AtomicInteger();

    public static void doSomeWork(int index) {
        log("started doSomeWork : " + index);
        // In this case, we are just blocking the thread by calling sleep.
        //It could be any IO call such as HTTP or File IO call.
        CommonUtil.sleep(5000); // blocking task
        log("finished doSomeWork : " + index);
    }

    public static void main(String[] args) {

        //Demo1
        int MAX_THREADS = 100_000; //10000, 100_000, 1000_000
        // For 1024 MB

       // int MAX_THREADS = 10;
        //Demo 2- Blocking nature of Java Threads
        // Change the no of MAX_THREADS to 10
        // Enable the loggers
        IntStream.rangeClosed(1, MAX_THREADS)
                .forEach((i) -> {
                    var threads = Thread.ofVirtual().start(() -> MaxVirtualThreads.doSomeWork(i));
                    atomicInteger.incrementAndGet();
                    log("No of threads : " + atomicInteger.get());
                });
        log("Program Completed!");
        CommonUtil.sleep(10000);
    }
}
````

- Virtual Threads good for.
    - High-concurrency web servers.
    - I/O-bound applications.

<div align="center">
    <img 
    src="Virtaul_Threads_Running.gif"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

# How VirtualThreads works under the hood? - Mounting / Unmounting Virtual Threads. ✅

<div align="center">
    <img 
    src="How_Virtaul_Threads_Work_Behind_Scenes.PNG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. **Virtual Threads** are managed by the **JVM**, **not** the **OS**!
2. **JVM** has own **scheduler** to schedule the **Virtual Threads** to the **Carrier Threads**!

<div align="center">
    <img 
    src="Virtaul_Thread_Scheduler.PNG"  
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. **Virtual Thread A** is mapped into **Carrier Thread 1**!

> [!NOTE]
> 📝 Number of the **Platform Threads**/**Carrier Threads** is a number of cores! 📝

<div align="center">
    <img 
    src="Virtaul_Threads_Mountin_And_Unmounting.gif"  
    alt="Modern Java - Multithreading in Java using Virtual Threads!" 
    width="600"/>
</div>

1. We will be having **4** different **Virtual Threads**!
2. **Virtual Threads** will be mapped into **Carrier Threads** for execution!
    - This is called **mounting**!
3. When the `.sleep(...)` is executed the **Virtual Thread** will get placed back form the **Carrier Thread**!
    - This is called **unmounting**!

<div align="center">
    <img 
    src="Virtaul_Threads_Mountin_And_Unmounting_In_HTTP_Call.gif" 
    alt="Modern Java - Multithreading in Java using Virtual Threads!" 
    width="600"/>
</div>

1. When we **make call** with the **HTTP Client**, the **Virtual Thread** is getting placed into **Carrier Thread**!
2. When code executed, then **Virtual Threads** are allocated back out of **Carrier Threads**! 
3. As soon as the **SOCKET (IO)** is receiving the bytes! The **Virtual Threads** are mounted back to the **Carrier Threads**!
    - With this one we can achieve these with only **couple platform threads**! 

- Code for the HTTP call:

````Java
public Movie getMovieById() {
    try {
        var request = requestBuilder(MOVIE_BY_ID_URL);

        HttpResponse<String> response =
                httpClient.send(
                        request,
                        HttpResponse.BodyHandlers.ofString()
                );

        System.out.println("Status code: " + response.statusCode());
        System.out.println("Headers: " + response.headers());

        return objectMapper.readValue(response.body(), Movie.class);

    } catch (IOException | InterruptedException e) {
        System.err.println(e);
        throw new RuntimeException(e);
    }
}
````

# Mounting and Unmounting threads in Action. ✅

- For **Platform Threads** the executing by one thread:
    ````Bash
    Platform Thread T1
        |
        v
    doSomeWork()
        |
        v
        blocks
        |
        X
        |
        unblocks
        |
        v
    continues
    ````

- We will be exploring the **Unmounting** and **Mounting** of the thread! 

````Java
package com.modernjava.virtualthreads;

import com.modernjava.util.CommonUtil;

import java.util.concurrent.atomic.AtomicInteger;
import java.util.stream.IntStream;

import static com.modernjava.util.LoggerUtil.log;

public class MaxVirtualThreads {

    static AtomicInteger atomicInteger = new AtomicInteger();

    public static void doSomeWork(int index) {
        log("started doSomeWork : " + index);
        // In this case, we are just blocking the thread by calling sleep.
        // It could be any IO call such as HTTP or File IO call.
        CommonUtil.sleep(5000); // blocking task
        log("finished doSomeWork : " + index);
    }

    public static void main(String[] args) {

        // Demo1.
        int MAX_THREADS = 10; //10000, 100_000, 1000_000
        // For 1024 MB

       // int MAX_THREADS = 10;
        // Demo 2- Blocking nature of Java Threads
        // Change the no of MAX_THREADS to 10
        // Enable the loggers
        IntStream.rangeClosed(1, MAX_THREADS)
                .forEach((i) -> {
                    var threads = Thread.ofVirtual().start(() -> MaxVirtualThreads.doSomeWork(i));
                    atomicInteger.incrementAndGet();
                    log("No of threads : " + atomicInteger.get());
                });
        log("Program Completed!");
        CommonUtil.sleep(10000);
    }
}
````

- We are calling the **Virtual Thread**, we can see the naming strategy:

<div align="center">
    <img
    src="Virtaul_Threads_Mounting_And_Unmounting_In_Virtaul_Thread.gif"  
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

- We can see that, the threads are having different name: 

<div align="center">
    <img 
    src="Unmounting_And_Mounting_For_The_Virtual_Thread.PNG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. We can see that the `doSomeWork : 7`
    - We can see that both **mounting** and **unmounting** have been done by the different **worker thread**, or the **carrier thread**! 
        - `[VirtualThread[#35]/runnable@ForkJoinPool-1-worker-6] - finished doSomeWork : 7`.
        - `[VirtualThread[#35]/runnable@ForkJoinPool-1-worker-5] - started doSomeWork : 7`.

<div align="center">
    <img 
    src="Number_Of_Cores_In_Machines.PNG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. Like we mentioned, we can have the **number of cores** as the in **carrier threads**!
    - **12** cores, therefore **12** carrier threads!

# Virtual Threads - `yield()` and `run()` using Continuation API. ✅

- This chapter: **Suspends** and **continues the task**, where it left of.

<div align="center">
    <img 
    src="Continuation_API_Is_Storing_The_Information.JPG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. When the thread is going into **sleep**, it needs to store the threads' context information.
    - That's where the **Continuation API** comes in!

<div 
align="center">
    <img 
    src="Virtual_Thread_Operations_yield_And_run.JPG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"/>
</div>

1. The **Continuation API** is way of **stopping** and **continuing** the program on specific place! 
2.  **Continuation API** stores different information about the programs currents situation!

<div 
align="center">
    <img 
    src="Virtaul_Thread_Continuatation_Flow_Chart.JPG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"
    />
</div>

- **Continuation API** is handling the inner mechanics of the handling the virtual threads!
        - 
# Pinned Virtual Threads. ✅

- This is **important concept**, if one introduced **virtual concept** to the old legacy system code base, where there is `synchronized` blocks! 

<div 
align="center">
    <img 
    src="Pinned_Thread.JPG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"
    />
</div>

1. **Pinned Thread** are not unmounted from the **carrier threads**, even if there is **blocking operation**!
2. This usually happens when there is `synchorinzed` block, where the blocking operation happens!


- Todo Pinned Virtaul Threads concept!

# Important Facts about VirtualThreads. ✅

<div 
align="center">
    <img 
    src="Important_Facts_About_Virtaul_Threads.JPG"
    alt="Modern Java - Multithreading in Java using Virtual Threads!"
    width="600"
    />
</div>

1. **Virtual Threads** makes sure, the threads are used **efficiently**!
2. If there is **I/O** operation, It's recommended to use **Virtual Threads**!
3. Pooling is for **expensive threads**, do not pool **virtual threads**!

# Quiz 01: Platform Threads and Virtual Threads. ✅


<details>
<summary 
id="Quiz_01_Question_01"
open="true"> <b>Question 01.</b> </summary>

<div align="center">
    <img src="Quiz 01/Q1_Question.PNG" width="600"/>
</div>

- My answer:

<div align="center">
    <img src="Quiz 01/Q1_Answer.PNG" width="600"/>
</div>

1. Virtual threads → lightweight concurrency → many more concurrent tasks with much lower thread-memory overhead.

</details>

<details>
<summary 
id="Quiz_01_Question_02"
open="true"> <b>Question 02.</b> </summary>


<div align="center">
    <img src="Quiz 01/Q2_Question.PNG" width="600"/>
</div>

- My answer:

<div align="center">
    <img src="Quiz 01/Q2_Answer.PNG" width="600"/>
</div>

1. These virtual threads are good for high concurrency and I/O- intensive operation! 

</details>



