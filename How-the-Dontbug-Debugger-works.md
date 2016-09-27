**(_Draft_)**

The Dontbug Debugger is a reversible debugger for PHP. Please see the [README](https://github.com/sidkshatriya/dontbug/blob/master/README.md) for an overview of its capabilities. This document is a technical overview of how the Dontbug Debugger actually _works_.

- If you just want to _use_ dontbug for its (awesome) reverse debugging abilities you _dont_ need to read this document
- If you're planning to contribute to Dontbug development or are just curious about how Dontbug gets the job done, please read how to [_use_](https://github.com/sidkshatriya/dontbug/blob/master/README.md) Dontbug first and then come back to this document

### Table of Contents
- [Introduction](#introduction)
 - [Roadmap to the Rest of the Document](#roadmap-to-the-rest-of-the-document)
- [How RR works (Briefly)](#how-rr-works-briefly)
 - [Reverse Execution in RR](#reverse-execution-in-rr)
- [Building a toy debugger on top of GDB & RR](#building-a-toy-php-debugger-on-top-of-gdb--rr)
 - [Implementing Line Breakpoints](#implementing-line-breakpoints)
 - [Getting the value of variables and inspecting the call stack](#getting-the-value-of-variables-and-inspecting-the-call-stack)
- [Implementing Debugger Functionalties](#implementing-debugger-functionalities)
 - [Implementing Line Breakpoints](#implementing-line-breakpoints-1)

## Introduction

Dontbug is a **reversible debugger** for PHP. This means that Dontbug allows you to move backwards and forwards in time while executing PHP scripts. It provides the normal facilities you would expect from debuggers such as breakpoints, ability to inspect the call stack and variables, stepping in/out of code etc. The twist is that it provides these facilities in both forward and reverse debugging flavors. So "step over", for instance, can be done as both "step over forwards" and "step over backwards" in PHP source code.

Dontbug uses capabilities provided by [Mozilla/RR](http://rr-project.org/) to run execution forwards and backwards. But RR does not know anything about PHP. To RR, the PHP interpreter is just like any other program written in C/C++. Dontbug therefore needs to build upon the foundations provided by RR to "expose" a debugger backend to PHP IDE debuggers like Netbeans PHP, Eclipse PDT and PhpStorm etc.

How exactly this happens is something that is the subject of this document.
 
But for now, as a first approximation, think of Dontbug as a program that sits between RR and the PHP IDE. Here is what happens when you debug a PHP script using Dontbug (this corresponds to what happens during `dontbug replay`):
 
 ```
 PHP IDE <---> Dontbug <---> GDB C/C++ Debugger <---> RR <---> PHP Interpreter
 ```
 
To the PHP IDE (Netbeans, PhpStorm, EclipsePDT), Dontbug appears just like any PHP debugger engine/backend and communicates with it using the [dbgp](https://xdebug.org/docs-dbgp.php) protocol. The dbgp protocol is the defacto standard for debuggers in the PHP world. Behind the scenes, Dontbug is communicating with RR by sending commands to the GNU GDB debugger. Dontbug talks to GDB using the [GDB/MI (Machine Interface) protocol](https://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI.html)<sup>[1](#foot1)</sup>. GDB in turn talks to RR using the [GDB Remote Protocol](https://sourceware.org/gdb/onlinedocs/gdb/Remote-Protocol.html). Finally RR controls the PHP interpreter using the [ptrace](http://man7.org/linux/man-pages/man2/ptrace.2.html) API.

Understanding how Dontbug works can often get confusing because the words "breakpoint", "stack" can mean different things in different contexts. To the PHP IDE, "breakpoints" mean _PHP script_ breakpoints. But to GDB and RR, "breakpoints" mean the breakpoints placed in the _C code_ of the PHP interpreter itself (the PHP interpreter is written in the C language). Similarly, the PHP IDE understands the "call stack" as the call stack of the currently executing PHP script (e.g. PHP function `foo()` calls PHP function `bar()` etc.). GDB/RR on the other hand understands the "call stack" as the call stack of the PHP interpreter executable `/usr/bin/php`. It is in the Dontbug [implementation](https://github.com/sidkshatriya/dontbug) where both of these worlds collide: the "C-code" world of GDB/RR and the "PHP script world" of the PHP IDE debugger. Very approximately speaking, Dontbug can be thought of as a translation layer between PHP world and C-world of GDB/RR.

What exactly is the role of GNU GDB? Basically, GDB mainly provides a well understood and widely used API for setting breakpoints, inspecting program values, asking for forward/reverse execution etc. Most of the heavy lifting is done by RR which is actually running the the PHP interpreter backwards/forwards, providing breakpoint functionality and so forth. GDB allows the creation of backend remote execution engines <sup>[2](#foot2)</sup>. So you may think of RR as a GDB remote execution engine with reverse execution powers. Note: GDB also provides its _own "native"_ reverse execution abilities but thats hundreds of times slower than what RR can do. Dontbug uses the reverse/forward execution abilities provided by RR and _not_ GDB.
 
Now, its important to keep in mind that RR is executing the _whole_ of the `/usr/bin/php` executable forwards and backwards as required. But, RR does not know _anything_ about PHP scripts. However Dontbug _knows_ about the internal structure of PHP interpreter and uses that knowledge to control the execution of the PHP interpreter. If you want to step forward or back one PHP statement, Dontbug sets the appropriate breakpoints using GDB/MI in `/usr/bin/php` C-code and asks RR to run forward/backwards accordingly.
  
Thus you can think of Dontbug as a program which understands the "C-level" execution of the PHP interpreter  and uses that "C-level" understanding of the execution to do the corresponding PHP execution demanded by the PHP IDE.
  
Dontbug also uses some facilities provided by the [Xdebug](https://xdebug.org) debugger to accomplish its goals. Xdebug is the the dominant debugger in the PHP world. Xdebug is loaded as a shared object (`xdebug.so`) by the PHP executable (PHP can be extended in various ways. Xdebug is built as a PHP "Zend Extension"). Now, Xdebug is a "traditional" debugger in the sense that debugging is only in the forward direction. This might be confusing because you might think, "Dontbug is already a PHP debugger then how does Xdebug come into the picture?" The answer is subtle, but more on that later. Fundamentally speaking, Dontbug does _not_ compulsorily need Xdebug to be present. But the presence of Xdebug has made the implementation of Dontbug much simpler. If you're super confused, don't worry, all will be explained in due course.
 
Now may be a good time to take a detour and understand how Mozilla/RR record/replay execution works. It will help you understand how Dontbug works on a more fundamental level. The RR project [homepage](http://rr-project.org) has some great videos on how RR works and how to use it. There is a fantastic [presentation](https://mozilla.github.io/rr/rr.html) on RR that should be not be missed. Once you come back, we will look at Dontbug in detail. There is a brief overview of how RR works also below, if you just want to read that.
 
### Roadmap to the rest of the document

- In [How RR Works](#how-rr-works-briefly) section there is a brief summary on how RR works
- In [Toy implementation of a PHP debugger](#building-a-toy-php-debugger-on-top-of-gdb--rr) we will understand how to build a toy version of the dontbug PHP debugger on top of GDB/RR
- In [Implementing Debugger Functionalities](#implementing-debugger-functionalities) we will learn how Dontbug provides all the functionalities of a normal debugger. You will also learn how Xdebug works alongside Dontbug
 
## How RR Works (Briefly)
 
RR is a record and replay framework. RR allows you to the record the execution of arbitrary programs. Later, you can replay the same program and obtain _exactly_ the same results as before. If you have a mathematical function eg. `sin(x)` or `fibonacci(x)` you don't need to do anything special: Running the function again on the same input will give you exactly the same result. Alas, most functions are not so well behaved: they read or write from network sockets or from arbitrary files or devices or use random numbers or ask the `time()`. They can (and usually do) give different results every time they execute. Making recorded executions exactly the same during future execution (for even non-deterministic code) is the core ability of RR.

Now it is probably impossible to decide by just _looking at source code_ to see which functions are pure (i.e. deterministic like `sin(x)`) or impure (i.e. non-deterministic). So RR does something interesting: whenever there is a Linux system call (i.e. a call handled by the Linux Kernel) it records the results of that system call. All reads/writes to network sockets or files or devices etc. at the end boil down to Linux Kernel calls so simply recording the results of system calls is a way to capture all non-determinism in your program. During the record phase, RR records result of all system calls into a trace log file. During the replay phase these system calls are **not** re-executed: the program that is being "replayed" is given an _illusion_ that they were executed. Behind the scenes RR is injecting the (previously recorded) result of the system calls from the trace log into the program being replayed.

This means that during replay read/write from a network socket is exactly what it was during record, or a call to `read()` from a file gives you the same data as before etc. so **each replayed execution is the same**. Note that this is a conceptual simplification: when the program is run again, a network socket is not _really_ created again in the Linux kernel network stack. But as far as the program being replayed is concerned, it does not know any better. All its "system calls" return the same results as before.

Linux provides some powerful APIs that allows RR to implement this functionality. The [`ptrace(2)`](http://man7.org/linux/man-pages/man2/ptrace.2.html) API allows a controlling program (RR in this case) to trap all system calls made by a tracee program (the PHP interpreter in our case). During record phase, every time the PHP interpreter make a system call, RR records the results. During replay RR reads the trace log and injects the results of these system calls into the program being replayed. **This mean that a recorded execution trace of PHP interpreter on a particular PHP script can be replayed again and again at any point in the future.**
 
This is of course a simplification of how RR works. RR has quite a few optimizations and tricks. For instance, by using the magic of `LD_PRELOAD`, RR can reduce the huge overhead of the `ptrace` API for syscall interception by injecting code into the tracee to create a _syscall buffer_. This syscall buffer allows some system calls to be recorded/replayed with lower overhead. RR also deals elegantly with multithreaded programs by using various CPU performance counters to record when exactly a thread was active and do the same scheduling during replay<sup>[3](#foot3)</sup>.

Please consult RR resources for more details, this is just an overview and does not do full justice to the various techniques and optimizations used by RR to do performant record/replay.

### Reverse Execution in RR

Till now we have been talking about record and replay. So where does _reverse execution_ come into the picture? **Actually it's the totally deterministic replay that makes reverse execution possible**. When you set a breakpoint (using GDB) to anywhere _before_ the current line of code, RR replays the program right from the beginning until it hits the breakpoint<sup>[4](#foot4)</sup>. Since there is a guarantee that each replay will be exactly like the record, we can do this without worrying that the program will give different results when run again. This is somewhat of a simplification: to prevent RR from having to replay from the beginning (which would be very slow), RR maintains checkpoints at various points of time of execution of the tracee. RR can start running the tracee from these checkpoints instead of the beginning. This makes reverse execution performant. 

## Building a toy PHP debugger on top of GDB & RR

In this section we will learn how to build a toy version of the Dontbug PHP debugger to illustrate some fundamental concepts. In the next section we will see how the Dontbug Debugger is actually implemented in its full complexity.

The PHP interpreter provides various mechanisms to extend/enhance/improve its out-of-the-box functionality. One such mechanism is to allow developers to build a _Zend Extension_. A [Zend Extension](https://wiki.php.net/internals/extensions) is an advanced way to extend/hook into PHP and should not be confused with [PHP Extensions](http://php.net/manual/en/internals2.structure.php) which is the more common way to extend/improve/enhance PHP. Most of the time, users install PHP extensions on their installations. PHP extensions talk to SQL databases, popular libraries like LibXML2, bzip2, iconv, image manipulation libraries like imagemagick, GD etc. PHP Extensions serve as bridge between PHP and native code. Zend Extensions on the other hand are more advanced "plugins" that allow you to hook deeply into the execution of the PHP interpreter itself. As an example, Zend Extensions can provide a callback function that will be called by the PHP interpreter every time a PHP statement is going to be executed (the statement handler callback) or a callback that will be called every time a PHP function is entered (function call begin handler) and so forth.

Till now whenever we have talked about the Dontbug Debugger, we have meant the golang executable (`dontbug`) that sits between GDB and a PHP IDE. Actually the Dontbug Debugger **also consists of a custom Zend Extension (`dontbug.so`)** that is dynamically loaded by the PHP interpreter. The source code for the Zend Extension is in the `ext` subfolder of the github repository and it is written in C.

At the core of the Dontbug Zend Extension implementation is the `dontbug_statement_handler()` callback function. Every time the PHP Interpreter is going to call a new PHP statement, it calls this function. Our  implementation of the Dontbug PHP debugger is centered around this function.

We're going to understand the actual `dontbug_statement_handler()` function in the next section. For now lets understand a toy version:

```c
// This function is called before every PHP statement that is
// about to be executed. This is a simplified/toy version.
void dontbug_statement_handler(zend_op_array *op_array) {
  zend_execute_data* execute_data = EG(current_execute_data);

  if (!execute_data) {
      return;
  }

  if (ZEND_USER_CODE(execute_data->func->type) && op_array->filename) {
      char *filename = ZSTR_VAL(op_array->filename); // PHP script filename
      int lineno = execute_data->opline->lineno;     // PHP script line number

      return;  // master breakpoint position
  }
}
```

Don't worry about the actual mechanics of how we actually register this callback with PHP -- its done in a very standard way. Try to understand the function itself.

The `op_array` is a structure that consists of the current set of PHP opcodes that are to be interpreted after the function returns. `zend_execute_data` is a structure that represents the current PHP stack entry. Every time a PHP function calls another PHP function a new `zend_execute_data` structure is allocated<sup>[5](#foot5)</sup>. You can traverse the full PHP call stack by simply chasing `execute_data->prev_execute_data`.

See the source code above and locate the `return;` statement a.k.a the _master breakpoint location_. Now lets assume the _master breakpoint location_ is in file `dontbug.c` on line 99. Given the above toy statement handler, how can we implement the debugger command that will take us to the "next" PHP statement (also known as step-into). The answer is straightforward:
- The PHP IDE sends the Dontbug Debugger i.e. the golang compiled executable (`dontbug`) a `step_into` dbgp command on TCP port 9000. In [dbgp protocol](https://xdebug.org/docs-dbgp.php) this looks like: `step_into -i 100`<sup>[6](#foot6)</sup>
- Remember that the PHP executable `/usr/bin/php` is additionally running with the Dontbug Zend Extension (`dontbug.so`) loaded. It is this shared object that has the `dontbug_statement_handler()` function defined in it. We now set a GDB breakpoint `b dontbug.c:99`. (Actually since we use GDB/MI to communicate with GDB, so it actually it looks like this `-break-insert --source dontbug.c --line 99`. But both forms are equivalent)
- We issue a `continue` command to GDB. (In GDB/MI it looks like: `-exec-continue`). The PHP interpreter starts executing again. We wait for execution to stop
- Once the execution stops, we need to know which PHP script and PHP script line number we have reached so that the PHP IDE can highlight the appropriate line. So, we issue `-data-evaluate-expression filename` and `-data-evaluate-expression lineno` GDB/MI commands (equivalent GDB commands would be `print filename` and `print lineno`). Lets say the returned `filename` is `/home/sidk/testd/drupal/index.php` and `lineno` is 14
- Finally Dontbug creates returns back XML to the PHP IDE:

```xml
<response xmlns="urn:debugger_protocol_v1" 
    xmlns:xdebug="http://xdebug.org/dbgp/xdebug"
    command="step_into" transaction_id="100"
    status="break" reason="ok">
      <xdebug:message filename="file:///home/sidk/testd/drupal/index.php" 
          lineno="14"></xdebug:message>
</response>
```

If you notice the use of the `xdebug` XML namespace for `<xdebug:message>` understand that it's nothing unusual. We're using the dbgp protocol that allows debuggers to add their own XML extensions for replies. The Xdebug debugger is a particular implementation of the dbgp protocol that is PHP focussed. In this case the Dontbug Debugger uses `<xdebug:message>` (instead of something like `<dontbug:message>`) because PHP IDE debuggers expect this specific element when an execution break happens.

So we've implemented the ability to `step_into` using GDB/RR. How would be implement **reverse** step-into? The answer is not difficult. First we have to realize that (currently) PHP Debuggers don't come with separate icons/buttons for forward/backward step-into. So, we need to tell Dontbug to switch to reverse mode. This is accomplished by pressing `r <enter>` on the Dontbug prompt. When that happens, Dontbug is put into reverse mode. When the user presses the step-into button, the same steps as above are followed. The main differences is that we issue a `-exec-continue --reverse` command instead of a `-exec-continue` command. This results in the debugger going "back" a single PHP statement. In GDB parlance, we've implemented `back`.

### Implementing Line Breakpoints

We've been able to implement `next` and `back` on top of GDB/RR. Given the above `dontbug_statement_handler()` function, how can we implement breakpoints in PHP scripts? i.e. If, for example, we have a script `cat.php` and we want a breakpoint on line `30` of that file?

A naive way might be to set the following breakpoint in GDB (the equivalent GDB/MI syntax is slightly different and not provided from now on for brevity):

```
b dontbug.c:99 if strcmp(filename, "full-path-to/cat.php) == 0 && lineno == 30
```
(Here `filename` and `lineno` are local variables in C-code)

In other words we create a conditional breakpoint. This approach is unviable. The main problem is that its going to be be quite slow. Every time a PHP statement is going to be executed, the CPU is going to have to execute a `strcmp()`. RR also does not behave nicely when conditional breakpoints involve executing functions (though this may have been a transient issue that has now been fixed).

In summary, while this is a theoretically sound approach, we'll need to take a better approach in the actual Dontbug implementation.

### Getting the value of variables and inspecting the call stack

The dgbp protocol allows the debugger to ask the debugger engine things like:

- What are the currently defined local variables and their values? (These correspond to the dbgp commands [`context_get`](https://xdebug.org/docs-dbgp.php#context-get), [`context_names`](https://xdebug.org/docs-dbgp.php#context-names), [`property_get`](https://xdebug.org/docs-dbgp.php#property-get-property-set-property-value), [`property_value`](https://xdebug.org/docs-dbgp.php#property-get-property-set-property-value))
- How deep is the current call? What does the current call stack look like? (These corresponds to the [`stack_depth`](https://xdebug.org/docs-dbgp.php#stack-depth), [`stack_get`](https://xdebug.org/docs-dbgp.php#stack-get) dbgp commands)

You will notice that we have not listed [`property_set`](https://xdebug.org/docs-dbgp.php#property-get-property-set-property-value). Since Dontbug (via RR) replays a recorded trace, you cannot persistently modify a PHP variable value in the debugger. **All variables (and "state") in the PHP script are read-only** as far as the debugger is concerned. This limitation is fundamental in the current record/replay architecture. Therefore, there is no hope in being able to implement `property_set` and we omit it. In practice, not being able to change a PHP variable on the fly during debugging is not such a big limitation as we rarely need to do that.

Coming back to the central question: How would we implement the various dbgp commands above? The answer is: **through RR diversion sessions**. RR diversion sessions allow you to call arbitrary functions defined in the tracee program codebase. These functions are executed in a `fork()` session so they don't interfere with the program being replayed.

The PHP interpreter supports eval in which you can evaluate any PHP expression. An interesting eval function is the [`zend_eval_stringl`](https://github.com/php/php-src/blob/PHP-7.0.11/Zend/zend_execute_API.c#L1104) function that will PHP evaluate a string. So if we want to get the value of a specific variable `$foo` in a diversion session in RR we can execute `print zend_eval_stringl("var_export($foo, true)", ...)` in GDB<sup>[7](#foot7)</sup>. To get the stack trace we can call the PHP function `debug_backtrace()` via `zend_eval_stringl`. Generally speaking though, an eval is unnecessarily "heavy-handed" for things like getting the stack trace or stack depth. Since can call *any* C function in the PHP interpreter code base, we can create "helper" C functions in the Dontbug Zend Extension that call PHP Zend API functions to implement `property_get`,`stack_get` etc. that we can subsequently call in diversion sessions.

So here is the approach we could take:
- Implement helper functions in C corresponding to `property_get`, `stack_get` in the Dontbug Zend Extension using the Zend API. Program these helper functions in such a way that they return XML strings (as per dbgp protocol) so that GDB/MI picks it up and passes it onto Dontbug
- When the PHP IDE sends the dbgp commands to Dontbug, execute the corresponding helper function in a RR diversion session. These diversion sessions will execute in a `fork()` and will have the correct PHP state  they need to at that stage of execution. The `fork()` takes place from wherever the replayed program is currently paused at in GDB.

This _is_ a viable approach and during initial experiments, Dontbug was to be implemented like this. **But this approach is actually quite ardous**. Now `property_get`, `stack_get`, `property_value` etc. all have quite complicated XML schemas and would need to be implemented from scratch by calling the appropriate PHP Interpreter API. But the Xdebug codebase already implements all the dbpgp commands like `property_get`, `property_value`, `stack_get` !!

**Idea: What if the Xdebug codebase was available to called by Dontbug whenever it wants?**

This is what we do in the current Dontbug implementation: when `dontbug record` happens, we make sure the Xdebug Zend extension (`xdebug.so`) is loaded. However, there **are no breakpoints set** during the record process so its as if we're running without a PHP debugger. At every point in time during recording, Xdebug maintains the appropriate data structures in its local and global variables but its services **are never required**. During replay we **can call Xdebug functions in RR diversion sessions**. We can do that because `xdebug.so` was part of the recording and therefore has got the appropriate global and init state locked into the recording.

So in summary, in the full Dontbug implementation, we call into Xdebug code (via RR Diversion sessions) **to implement functionality that needs us to get the value of PHP variables or inspect the call stack**. When it comes to breakpoints and script forward/reverse execution we use GDB/RR in the manner described already. Note that we *cannot* use Xdebug breakpoint functionality by calling Xdebug code in diversion sessions because the execution has already been recorded in advance and the whole recorded session is read-only anyways.

## Implementing Debugger Functionalities

In this section we look at how things are actually implemented in the Dontbug debugger. We are no longer talking about the toy implementation.

This is the full `dontbug_statement_handler()` function. Please look at this function carefully. There are some new things here but everything will be explained.

```c
void dontbug_statement_handler(zend_op_array *op_array) {
    zend_execute_data* execute_data = EG(current_execute_data);

    if (!execute_data) {
        return;
    }

    if (ZEND_USER_CODE(execute_data->func->type) && op_array->filename) {
        // Here just for gdb purposes
        char *filename = ZSTR_VAL(op_array->filename);
        // php line number
        int lineno = execute_data->opline->lineno;

        // stack depth
        // XG is the macro for the xdebug globals variable
        // XG(level) is equivalent to xdebug_globals.level
        unsigned long level = XG(level);

        // level related breakpoints
        dontbug_level_location(level, filename, lineno);

        // Pass the zend_string and not the cstring
        dontbug_break_location(op_array->filename, execute_data, lineno, level);

        return;  // master breakpoint position
    }
}
```

### Implementing Line breakpoints

Let's understand how Dontbug implements line breakpoints with an example. Say you have a PHP project with PHP files within the `/home/sidk/php-play` folder. Assume that the PHP files don't `include()` or `require()` any PHP files outside this directory. In other words, the `/home/sidk/php-play` folder is the "PHP source root directory" (see `dontbug record --help` for more details on PHP source directories).

Furthermore, assume that the `php-play` directory contains the following PHP files:

```bash
/home/sidk/php-play/new/print.php
/home/sidk/php-play/new/list.php
/home/sidk/php-play/index.php
/home/sidk/php-play/tst.php
/home/sidk/php-play/print.php
/home/sidk/php-play/test.php
/home/sidk/php-play/foobar.php
/home/sidk/php-play/another.php
/home/sidk/php-play/phpinfo.php
```

So if we run this project (with `index.php` as the initial PHP file), the PHP interpreter may need to interpret any of these PHP files, depending on how these files call each other. Now, if we wish to debug this project in PHP IDE like PhpStorm, Dontbug should allow breakpoints to be placed in any of these files.

To accomplish this requirement, when we do `dontbug record /home/sidk/php-play`, Dontbug compiles the `dontbug.so` Zend extension whose source code is the `ext/dontbug` folder of the github repo along with some dynamically generated C code which is **specific** to the `/home/sidk/php-play` project. Here is an excerpt of the generated code:

```c
// file dontbug_break.c
void dontbug_break_location(zend_string* zfilename, zend_execute_data *execute_data, int lineno, unsigned long level) {
    zend_ulong hash = zfilename->h;
    char *filename = ZSTR_VAL(zfilename);

    if (hash == Z_UL(15356533969297793014)) {
        // hash == 15356533969297793014
        return; //### /home/sidk/php-play/test.php
    } else if (hash < Z_UL(15356533969297793014)) {
        if (hash == Z_UL(13944496156718642123)) {
            // hash == 13944496156718642123
            return; //### /home/sidk/php-play/new/list.php
        } else if (hash < Z_UL(13944496156718642123)) {
            // hash == 10514725896023383951
            return; //### /home/sidk/php-play/foobar.php
        } else {
            if (hash == Z_UL(14936857711330785703)) {
                // hash == 14936857711330785703
                return; //### /home/sidk/php-play/another.php
            } else {
                // hash == 14959553872593471658
                return; //### /home/sidk/php-play/phpinfo.php
            }
        }
    } else {
        if (hash == Z_UL(17446521398817570172)) {
            // hash == 17446521398817570172
            return; //### /home/sidk/php-play/new/print.php
        } else if (hash < Z_UL(17446521398817570172)) {
            // hash == 17235116854503738705
            return; //### /home/sidk/php-play/tst.php
        } else {
            if (hash == Z_UL(17926887926721582222)) {
                // hash == 17926887926721582222
                return; //### /home/sidk/php-play/index.php
            } else {
                // hash == 17926897948860496515
                return; //### /home/sidk/php-play/print.php
            }
        }
    }
}
```

This code looks complicated but is actually quite simple; please read it. The function `dontbug_break_location()` is called by `dontbug_statement_handler()` function. Now strings in PHP are represented by the `zend_string` struct. Each [`zend_string`](https://github.com/php/php-src/blob/PHP-7.0.11/Zend/zend_types.h#L161) has a hash (calculated using the "Daniel J. Bernstein Times 33 with Addition" string hashing algorithm) which makes is easy to compare two strings for equality (assuming we don't have a hash collision, of course). In the above code, the variable `hash` represents the hash of the full path of the PHP file that is currently being interpreted and`lineno` is the line number of the current PHP file being interpreted.

You will also notice that each PHP file in `/home/sidk/php-play` has its own `if/else/else if` with a `return;` statement in the generated source e.g. for `/home/sidk/php-play/tst.php` we have:

```c
// dontbug_break.c
// Assume the code has the source line numbers as indicated in the comments
...
...
/*line 54*/        } else if (hash < Z_UL(17446521398817570172)) {
/*line 55*/            // hash == 17235116854503738705
/*line 56*/            return; //### /home/sidk/php-play/tst.php
/*line 57*/        } else {
...
...
```

**So if we want to place a breakpoint in file `tst.php` line 333** we can place the following breakpoint using GDB:

```
b dontbug_break.c:56 if lineno == 333
```

Elaborating, this is the breakpoint setting workflow:
- PHP IDE sends dbgp command [`breakpoint_set`](https://xdebug.org/docs-dbgp.php#id44) that looks like  `breakpoint_set -i 33 -t line -f file:///home/sidk/php-play/tst.php -n 333`
- Dontbug looks up source line number at which `return; //### /home/sidk/php-play/tst.php` is mentioned in a golang `map[string]int`. This map is prepared in advance by processing the `dontbug_break.c` file (very early during `dontbug replay`) 
- Dontbug places the breakpoint using GDB/MI
- In the future, whenever this breakpoint is hit while running forward/backward, Dontbug returns the appropriate XML back to the PHP IDE

This approach has many advantages over the naive approach discussed earlier:
- No function needs to be executed (e.g. the `strcmp` function that needed to be executed in the conditional breakpoint in the [naive approach](#implementing-line-breakpoints))
- If PHP is not interpreting `tst.php`, the `else if` statement (line 54 onwards) is never true and GDB does not even need to evaluate the conditional breakpoint placed on line 56 (thus saving us from the killing performance hit of a conditional breakpoint).

Look at `dontbug_break_location()`. At each C code indentation level you only have a single `if` and `else` (with a single `else if` sometimes). Inside the `if/else/else` if you have you will have a nested `if/else if/else`. **This generated code is structured as a binary search for a matching`hash`**. Because its a binary search its extremely fast and this approach can scale.

Consider this: A vanilla Dupal 8 install has ~9000 PHP files. Lets say the Drupal PHP source is at `/home/sidk/testd/drupal82`. When we do `drupal record /home/sidk/testd/drupal82` we generate a file `dontbug_break.c` which has a huge `dontbug_break_location()` function in `dontbug_break.c`. This generated function is approximately 36000 lines of C code long!

```c
void dontbug_break_location(zend_string* zfilename, zend_execute_data *execute_data, int lineno, unsigned long level) {
    zend_ulong hash = zfilename->h;
    char *filename = ZSTR_VAL(zfilename);

    if (hash == Z_UL(13945946094730388462)) {
        // hash == 13945946094730388462
        return; //### /home/sidk/testd/drupal82/core/lib/Drupal/Core/Theme/ActiveTheme.php
    } else if (hash < Z_UL(13945946094730388462)) {
        if (hash == Z_UL(11634453371230061943)) {
            // hash == 11634453371230061943
            return; //### /home/sidk/testd/drupal82/vendor/phpunit/phpunit/src/Framework/Constraint/Attribute.php
        } else if (hash < Z_UL(11634453371230061943)) {
            if (hash == Z_UL(10424772969510268645)) {
                // hash == 10424772969510268645
                return; //### /home/sidk/testd/drupal82/core/modules/taxonomy/src/Tests/Views/TaxonomyRelationshipTest.php
            } else if (hash < Z_UL(10424772969510268645)) {
                if (hash == Z_UL(9809122038075710629)) {
                    // hash == 9809122038075710629
                    return; //### /home/sidk/testd/drupal82/core/modules/system/tests/modules/keyvalue_test/keyvalue_test.module
                } else if (hash < Z_UL(9809122038075710629)) {
...
...
...
```

But traversing `dontbug_break_location()` function (which is placed in `dontbug.so`) when `/usr/bin/php` runs is extremely fast. In the worst case you would need to evaluate approximately log2(9000) or approx 14 `if` statements (which is hardly anything).

The `dontbug_break_location()` function is generated automatically behind the scenes and gives Dontbug the ability to add breakpoints in C code that maps back to line breakpoints in PHP scripts!

Another interesting thing about `dontbug_break_location()` is that you always end up in a `return;` statement and nothing useful is done by the function (except serve as a source code "bed" where you can place breakpoints via GDB/MI). So we must always compile the `dontbug.so` Zend extension as `-g -O0` i.e. with debugging information and without any optimizations. If we applied optimizations, the C compilation would probably remove most of the code in `dontbug_break_location()` as dead code (code that does not accomplish anything useful).

### Implementing Step Over

### Getting the value of variables and inspecting the call stack


<a name="foot1">[1]</a> Dontbug uses the excellent golang library [cyrus-and/gdb](https://github.com/cyrus-and/gdb) to send GDB/MI commands to GDB

<a name="foot2">[2]</a> GDB internals make for very interesting reading. [Here](http://www.aosabook.org/en/gdb.html) is an excellent resource

<a name="foot3">[3]</a> Note that RR runs all programs on one core only, even if you have a multicore CPU. Therefore RR supports concurrency but not parallelism

<a name="foot4">[4]</a> Its slightly more complicated: RR needs to hit the breakpoint as many times as possible and only take the last hit before it comes back to the current instruction. Because only that would be the correct "reverse" run

<a name="foot5">[5]</a> This is a slight simplication: PHP functions can also call special C functions which are registered with the PHP interpreter. These "internal" functions also will get their own zend_execute_data structure as of PHP 7.0

<a name="foot6">[6]</a> The `-i` flag is a just a monotonically increasing sequence number required by the dbgp protocol so that each command can be uniquely referred to in the debug engine's response

<a name="foot7">[7]</a> In practice, we would _not_ call `zend_eval_stringl` directly from GDB but we would create a helper function in the Dontbug Zend extension code which would setup all the required arguments before calling `zend_eval_stringl` but the concept remains the same