# How does the Dontbug Debugger work (DRAFT)

The Dontbug debugger is a reversible debugger for PHP. Please see the [README](/README.md) for an overview of its capabilities. This document is a technical overview of how the Dontbug Debugger actually _works_. 

- If you just want to _use_ dontbug for its (awesome) reverse debugging abilities you _dont_ need to read this document
- If you're planning to contribute to Dontbug development or are just curious about how Dontbug gets the job done, please read how to [_use_](/README.md) Dontbug first and then come back to this document

## Introduction

Dontbug is a **reversible debugger** for PHP. This means that Dontbug allows you to move backwards and forwards in time while executing PHP scripts. It provides the normal facilities you would expect from debuggers such as breakpoints, ability to inspect the call stack and variables, stepping in/out of code etc. The twist is that it provides these facilities in both forward and reverse debugging flavors. So "Step Over", for instance, can be done as both "Step Over Forwards" and "Step Over Backwards" in source code.

Dontbug uses capabilities provided by [Mozilla/RR](http://rr-project.org/) to run execution forwards and backwards. But RR does not know anything about PHP. To RR, the PHP interpreter is just like any other program written in C/C++. Dontbug therefore needs to build upon the foundations provided by RR to "expose" a debugger backend to PHP IDE debuggers like Netbeans PHP, Eclipse PDT and PhpStorm etc. 

How exactly this happens is something that is the subject of this document.
 
 But for now, as a first approximation, think of Dontbug as a program that sits between RR and the PHP IDE. Here is what happens when you debug a PHP script using Dontbug (this corresponds to what happens during `dontbug replay`): 
 
 ```
 PHP IDE <---> Dontbug <---> GDB C/C++ Debugger <---> RR <---> PHP Interpreter
 ```
 
To the PHP IDE (Netbeans, PhpStorm, EclipsePDT), Dontbug appears just like any PHP debugger "engine"/backend and communicates with it using the [dbgp](https://xdebug.org/docs-dbgp.php) protocol. The dbgp protocol is the defacto standard for debuggers in the PHP world. Behind the scenes, Dontbug is communicating with RR via the GNU GDB debugger. Dontbug talks to GDB using the [GDB/MI (Machine Interface) protocol](https://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI.html) [1]. GDB in turn talks to RR using the [GDB Remote Protocol](https://sourceware.org/gdb/onlinedocs/gdb/Remote-Protocol.html). Finally RR controls the PHP interpreter using the [ptrace](http://man7.org/linux/man-pages/man2/ptrace.2.html) API.

Understanding how dontbug works can often get confusing because the words "breakpoint", "stack" can mean different things in different contexts. To the PHP IDE, "breakpoints" mean _PHP script_ breakpoints. But to GDB and RR, "breakpoints" mean the breakpoints placed in the _C-code_ of the PHP interpreter itself (the PHP interpreter is written in the C language). Similarly, the PHP IDE understands the "call stack" as the call stack of the currently executing PHP script (e.g. PHP function `foo()` calls PHP function `bar()` etc.). GDB/RR on the other hand understands the "call stack" as the call stack of the PHP interpreter executable `/usr/bin/php`. It is in the Dontbug [implementation](https://github.com/sidkshatriya/dontbug) where both of these worlds collide: the "C-code" world of GDB/RR and the "PHP script world" of the PHP IDE debugger. Very approximately speaking, dontbug can be thought of as a translation layer between PHP world and C-world of GDB/RR.

What exactly is the role of GNU GDB? Basically, GDB mainly provides a well understood and widely used API for setting breakpoints, inspecting program values, asking for forward/reverse execution etc. Most of the heavy lifting is done by RR which is actually running the the PHP interpreter backwards/forwards, providing breakpoint functionality and so forth. GDB allows the creation of backend remote execution engines [2]. So you may think of RR as a GDB remote execution engine with reverse execution powers. Note: GDB also provides its _own "native"_ reverse execution abilities but thats hundreds of times slower than what RR can do. Dontbug uses the reverse/forward execution abilities provided by RR and _not_ GDB.
 
Now, its important to keep in mind that RR is executing the _whole_ of the `/usr/bin/php` executable forwards and backwards as required. But, RR does not know _anything_ about PHP scripts. However dontbug _knows_ about the internal structure of PHP interpreter and uses that knowledge to control the execution of the PHP interpreter. If you want to step forward or back one PHP statement, dontbug sets the appropriate breakpoints using GDB/MI in `/usr/bin/php` C-code and asks RR to run forward/backwards accordingly.
  
  Thus you can think of Dontbug as a program which understands the "C-level" execution of the PHP interpreter  and uses that "C-level" understanding of the execution to do the corresponding PHP execution demanded by the PHP IDE. 
  
  Dontbug also uses some facilities provided by the [Xdebug](https://xdebug.org) debugger to accomplish its goals. Xdebug is the the dominant debugger in the PHP world. Xdebug is loaded as a shared object (`xdebug.so`) by the PHP executable (PHP can be extended in various ways. Xdebug is built as a PHP "Zend Extension"). Now, Xdebug is a "traditional" debugger in the sense that debugging is only in the forward direction. This might be confusing because you might think, "Dontbug is already a PHP debugger then how does Xdebug come into the picture?" The answer is subtle, but more on that later. Fundamentally speaking, Dontbug does _not_ compulsorily need Xdebug to be present. But the presence of Xdebug has made the implementation of Dontbug much simpler. If you're super confused, don't worry, all will be explained in due course.
 
 Now may be a good time to take a break and understand how Mozilla/RR record/replay execution works. It will help you understand how Dontbug works on a more fundamental level. The RR project [homepage](http://rr-project.org) has some great videos on how RR works and how to use it. There is a fantastic [presentation](https://mozilla.github.io/rr/rr.html) on RR that should be not be missed. Once you come back, I will look at Dontbug in detail. There is a brief overview of how RR works also below if you just want to read that.
 
### Roadmap to the rest of the document

- In **How RR Works** section there is a brief summary on how RR works
- In **Crude implementation of a PHP debugger** you will understand how to build a crude PHP dontbug-precursor debugger on top of GDB/RR
- In **Making it Run Fast** you will learn how the precursor debugger can be made more perfomant. This is how Dontbug is actually implemented.
- In **Implementing Debugger Functionalities** you will learn how Dontbug provides all the _basic_ functionalities of a normal debugger. You will also learn how Xdebug works alongside Dontbug.
 
## How RR Works (Briefly)
 
RR is a record and replay framework. RR allows you to the record the execution of arbitrary programs. Later, you can replay the same program and obtain _exactly_ the same results as before. If you have a mathematical function eg. `sin(x)` or `fibonacci(x)` you don't need to do anything special: Running the function again on the same input will give you exactly the same result. Alas, most functions are not so well behaved: they read or write from network sockets or from arbitrary files or devices or use random numbers or ask the `time()`. They can (and usually do) give different results everytime they execute. Making recorded executions exactly the same during future execution (for even non-deterministic code) is the core ability of RR.

Now it is probably impossible to decide by just _looking at source code_ to see which functions are pure (i.e. deterministic like `sin(x)`) or impure (i.e. non-deterministic). So RR does something interesting: whenever there is a Linux system call (i.e. a call handled by the Linux Kernel) it records the results of that system call. All reads/writes to network sockets or files or devices etc. at the end boil down to Linux Kernel calls so simply recording the results of system calls is a way to capture all non-determinism in your program. During the record phase, RR records result of all system calls into a trace log. During the replay phase these system calls are **not** re-executed: the program that is being "replayed" is given an _illusion_ that they were executed. Actually, RR is injecting the result of the system calls from the trace log into the program being replayed. 

This means that during replay read/write from a network socket is exactly what it was during record, or a call to `read()` from a file gives you the same data as before etc. so **each replayed execution is the same**. Note that this is a conceptual simplification: when the program is run again, a network socket is not _really_ created again in the Linux kernel network stack. But as far as the program being replayed is concerned, it does not know any better. All its "system calls" return the same results as before. 

Linux provides some powerful APIs that allows  RR to implement this functionality. The [`ptrace(2)`](http://man7.org/linux/man-pages/man2/ptrace.2.html) API allows a controlling program (RR in this case) to trap all system calls made by a tracee program (the PHP interpreter in our case). During record phase, every time the PHP interpreter make a system call, RR records the results. During replay RR reads the trace log and injects the results of these system calls into the program being replayed. **This mean that a recorded execution trace of PHP interpreter on a particular PHP script can be replayed again and again at any point in the future.**
 
This is of course a simplication of how RR works. RR has quite a few optimizations and tricks. For instance, By using the magic of `LD_PRELOAD`, RR can reduce the huge overhead of the `ptrace` API for syscall interception by injecting code into the tracee to create a _syscall buffer_. This syscall buffer allows some system calls to be recorded/replayed with lower overhead. RR also deals elegantly with multithreaded programs by using various CPU performance counters to record when exactly a thread was active and do the same scheduling during replay [3]. 

Please consult RR resources for more details, this is just an overview and does not do full justice to the various techniques and optimizations used by RR to do performant record/replay.

### Reverse Execution in RR

Till now we have been talking about record and replay. So where does reverse execution come into the picture? **Actually its the totally deterministic replay that makes "reverse" execution possible**. When you set a breakpoint (using GDB or GDB/MI) to anywhere _before_ the current CPU instruction, RR replays the program right from the beginning until it hits the breakpoint [4]. Since there is a guarantee that each replay will be exactly like the record, we can do this without worrying that the program will give different results when run again. This is somewhat of a simplification: to prevent RR from having to replay from the beginning (which would be very slow), RR maintains checkpoints in various parts of execution. This makes reverse execution performant.   


[1] Dontbug uses the excellent golang library [cyrus-and/gdb](https://github.com/cyrus-and/gdb) to send GDB/MI commands to GDB

[2] GDB internals make for very interesting reading. [Here](http://www.aosabook.org/en/gdb.html) is an excellent resource.

[3] Note that RR runs all programs (even if you have a multicore CPU) on one core only.

[4] Its slightly more complicated: RR needs to hit the breakpoint as many times as possible and only take the last hit before it comes back to the current instruction. Because only that would be the correct "reverse" run.
