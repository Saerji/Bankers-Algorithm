# Banker's Algorithm: Resource Allocation and Safe State Checking

## 1. Introduction

In operating systems, the Banker's Algorithm is a resource-allocation
algorithm that determines whether a system is in a safe or unsafe state.
It checks the resources currently assigned or allocated to each process,
the maximum resources required, and the resources still available.

This program allows users to enter the number of processes, resource
types, total resource instances, maximum resource requirements, and
allocated resources. After receiving the information, the program
calculates the Need and Available resources and performs a safety check.

## 2. System Requirements

To use the program, you need:

-   Java Development Kit (JDK)
-   Visual Studio Code or GitHub Codespaces
-   The Banker's Algorithm source code

## 3. How to Run the Program

Follow these steps to execute the program:

1.  Open the Banker's Algorithm project in Visual Studio Code or GitHub
    Codespaces.

2.  Open the Terminal.

3.  Compile the Java files:

    ``` bash
    javac src/*.java
    ```

4.  Press Enter and wait for the compilation to finish.

5.  Run the program:

    ``` bash
    java -cp . src.Main
    ```

6.  Press Enter to start the program.

## 4. Required Information

The program will ask users to provide the following information:

1.  **Number of processes** -- Enter the total number of processes that
    will participate in resource allocation.
2.  **Number of resource types** -- Enter the number of different
    resource types available in the system.
3.  **Total resource instances** -- Enter the total instances available
    for each resource type.
4.  **Maximum matrix** -- Enter the maximum number of resources that
    each process may need.
5.  **Allocation matrix** -- Enter the number of resources currently
    allocated to each process.

## 5. Displaying the Resource Allocation Summary

After entering all the required information, the program automatically
calculates and displays a summary table containing the resource
allocation details of each process.

  Column       Description
  ------------ ----------------------------------------------------------
  Process      Identifies each process (P0, P1, P2, etc.).
  Allocation   Shows the resources currently assigned to each process.
  Max          Displays the maximum resources required by each process.
  Need         Shows the additional resources required by each process.

The Need Matrix is calculated using:

**Need = Max − Allocation**

## 6. Understanding Resource Information

Below the resource allocation summary, the program displays three
important resource values:

-   **Total Resources:** The total number of resource instances
    available in the system.
-   **Total Allocated:** The total number of resource instances
    currently assigned to all processes.
-   **Available:** The remaining resource instances that are not
    currently allocated.

Formula:

**Available = Total − TotalAllocated**

## 7. Checking the System's Safe State

After displaying the resource allocation summary, the program
automatically performs the Banker's Algorithm safety check.

The console displays the following:

-   **Work:** The available resources currently being evaluated.
-   **Need:** The additional resources required by each process.
-   **True/False:** Indicates whether a process can finish using the
    current available resources.
-   **New Available:** Displays the updated resources after a process
    successfully finishes.

The program continues checking processes until no additional process can
finish.

## 8. Viewing the Final Result

After the safety check, the program displays the final system status.

### SAFE STATE

The program displays:

``` text
The system is in SAFE state!
```

This means all processes can finish in a possible execution order
without causing a deadlock.

### UNSAFE STATE

The program displays:

``` text
The system is in UNSAFE.
```

This means the program could not find a sequence in which all processes
can finish using the available resources.

## 9. Closing the Program

Once the final result is displayed, the program automatically closes the
Scanner and terminates after execution.

To run another calculation, users must run `Main.java` again.

## 10. Troubleshooting

  -----------------------------------------------------------------------
  Problem                             Solution
  ----------------------------------- -----------------------------------
  Program does not start              Check the Java installation and
                                      project configuration.

  Incorrect calculations              Review the entered Total, Max, and
                                      Allocation values.

  Negative available resources        Verify that total resources are
                                      sufficient for the current
                                      allocations.

  Compilation error                   Check the Java syntax and package
                                      declaration.

  Invalid input                       Enter numerical values as requested
                                      by the program.
  -----------------------------------------------------------------------

## 11. Case Screenshots

Add screenshots of the program execution in this section:

-   **A. Input:** Screenshot showing the entered number of processes,
    resource types, total instances, maximum matrix, and allocation
    matrix.
-   **B. Output:** Screenshot showing the resource allocation summary,
    safety-check steps, and final SAFE or UNSAFE result.

------------------------------------------------------------------------

**Project:** Banker's Algorithm -- Resource Allocation and Safe State
Checking
