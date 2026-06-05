# BarrierSyncProblem — Lab 02

**Escuela Colombiana de Ingeniería**
**Software Architectures (ARSW)**
**Workshop: Synchronization — Barrier Synchronization Pattern**

---

## Description

This laboratory studies the race condition problem that arises when the main thread of a program attempts to read results from worker threads that have not yet finished their execution. As a solution, the **barrier synchronization pattern** is implemented, which forces the main thread to wait until all worker threads have completed before continuing with the processing of their results.

---

## Project Structure

The project contains two main classes located in the `edu.eci.arsw.samples` package:

**HiloProc** represents a worker thread that simulates a task of variable duration. Upon initialization, each instance receives a numeric identifier and randomly generates a waiting period between 0 and 5000 milliseconds. During execution, the thread performs 10 iterations printing its progress to the console, and upon completion records the total time it took to finish its task.

**Main** is the main program. Its responsibility is to create 20 instances of `HiloProc`, launch them all, and once they have finished, calculate and print the average of their execution times.

---

## The Problem: Race Condition

In the original version of the program, the main thread launches all the worker threads and immediately proceeds to read their results, without waiting for them to finish. Since the threads have barely started their execution at that point, the time recorded by each one is zero, which produces an average of zero — an incorrect result.

This is evident when running the program: the message with the average appears at the beginning of the console output, before the threads have even printed their first progress update. The program does not crash or throw errors; it simply produces an invalid result silently, which makes this type of bug especially difficult to detect.

---

## The Solution: Barrier Pattern with join()

To fix the problem, the barrier synchronization pattern is applied using the `join()` method of the `Thread` class. This method causes the invoking thread to block and remain waiting until the target thread has finished its execution.

A loop is added between the launching of the threads and the calculation of the average, in which the main thread calls `join()` on each of the 20 threads. This creates an effective barrier: the main thread cannot advance until the last thread has finished. Only then are the values returned by `getResultado()` valid and the calculated average reflects reality.

With this modification, when the program is executed the message with the average appears at the end, after all threads have printed their full progress up to 100%, which confirms that the synchronization is working correctly.

---

## Results Comparison

| Version | Average Result | Correct |
|---|---|---|
| Without join() | 0 ms | No |
| With join() | ~25000–35000 ms | Yes |

---

## Key Concepts

**Thread:** a unit of concurrent execution within a process. Multiple threads can run simultaneously and share the memory of the process.

**Race Condition:** an error that occurs when the result of a program depends on the uncontrolled order in which threads access or modify shared resources.

**Barrier Pattern:** a synchronization mechanism that prevents one or more threads from advancing until a set of concurrent operations has completed.

**Thread.join():** a method that blocks the current thread until the thread on which it is invoked has finished its execution. It is the most straightforward way to implement a barrier in Java.

---

## Alternatives to the Barrier Pattern

In addition to `join()`, Java offers other tools for implementing barriers and synchronization:

`CountDownLatch` allows defining a counter that is decremented each time a thread completes an operation. The main thread remains blocked until the counter reaches zero.

`CyclicBarrier` is a reusable barrier in which all participating threads wait for each other at a meeting point before continuing.

`Phaser` is the most flexible version of the above, allowing synchronization in multiple phases and with a variable number of participants.

---

## Compiling and Running

The project is compiled and executed from the root folder using the Java compiler. It is important to specify the ISO-8859-1 encoding when compiling, since the source files contain special Spanish characters encoded in that format.

---

## Documentation

The official workshop statement can be found in the file [EjercicioBarrierSync.pdf](docs/EjercicioBarrierSync.pdf), published by the Escuela Colombiana de Ingeniería. That document describes the context of the problem, the steps the student must follow, and the submission criteria. Reading it before reviewing the code is recommended, as it provides the conceptual framework upon which this laboratory was developed.

---

## Author

**Carl Job**
Software Architectures — ARSW
Escuela Colombiana de Ingeniería Julio Garavito