# Lecture 1: Java Basics | Backend Mastery – Notes

## 1. Introduction to the Course
The "Backend Mastery" series is designed to teach programming from "under the hood", covering how things work beyond simple syntax. This first episode focuses on **Java basics**, including classes, objects, memory management, and data types.

## 2. Setting Up the Environment
To start coding in Java, the following tools are required:
*   **Editor:** Visual Studio Code (VS Code) is recommended for beginners.
*   **Java Development Kit (JDK):** This includes all necessary libraries and the **Java Virtual Machine (JVM)**.
*   **Verification:** You can verify the installation by typing `javac` in the terminal; it should display help information if correctly installed.

## 3. Creating Your First Program
A basic Java file (e.g., `test.java`) follows a specific structure:
*   **Class Definition:** The file name must match the class name (e.g., `public class test`).
*   **Main Method:** The entry point for the compiler is `public static void main(String[] args)`.
*   **Output:** `System.out.println("Hello World")` is used to print text followed by a new line.

## 4. Classes and Objects (OOP Concepts)
Java treats everything as **Classes and Objects**, which are modelled after real-world entities.
*   **Class:** A **template** or blueprint. For example, a `Car` class defines properties like tires and seats, and methods like `drive()`.
*   **Object:** A specific **instance** of a class. While there is one `Human` class, there are billions of human objects.
*   **Syntax:** An object is created using the `new` keyword: `Car c1 = new Car();`.

## 5. Compilation and Execution
1.  **Compilation:** The Java compiler (`javac`) converts `.java` files into `.class` files containing **Bytecode**.
2.  **Process:** A running program is called a **Process**. It uses system resources like RAM and CPU.
3.  **Portability:** Bytecode can run on any operating system (Windows, Mac, Linux) via the JVM.

## 6. Memory Management
Memory in Java is divided into two primary areas in the RAM: **Stack** and **Heap**.

### The Stack
*   **Purpose:** Stores **function calls** and **local variables** (e.g., `int x = 2`).
*   **Mechanism:** Uses **Push and Pop** operations based on **LIFO** (Last In, First Out).
*   **Scope:** Each thread has its own private stack. When a function finishes, its data is "popped" and memory is freed immediately.

### The Heap
*   **Purpose:** Stores all **Objects** (e.g., `c1` from the `Car` class).
*   **Mechanism:** Memory is **shared** across all threads.
*   **Garbage Collection (GC):** Unlike the stack, heap memory is not cleared automatically when a function ends. Java uses **Garbage Collection** to intelligently clear unused objects from the heap during runtime to free up memory.

## 7. Key Syntax and Keywords
*   **`public`:** An access modifier that allows a class or method to be used anywhere.
*   **`static`:** Means the method belongs to the class itself rather than a specific object. It is loaded into memory immediately and can be called without creating an instance.
*   **`void`:** A return type indicating the method does not return any value.
*   **`String[] args`:** A list (array) of strings representing command-line arguments passed to the program.
*   **Indexing:** In Java, indexing starts at **0**.

## 8. Data Types: Primitives and Wrappers
Java uses two categories for data storage:

| Category | Types | Details |
| :--- | :--- | :--- |
| **Primitives** | `int`, `char`, `byte`, `short`, `long`, `float`, `double` | Basic types built into the language. `int` typically takes 4 bytes (32 bits). |
| **Wrappers** | `Integer`, `String`, `Long` | Classes defined on top of primitives that offer extra functionality (e.g., `Integer.toString(a)`). |

*Note: In Java, `char` values are enclosed in single quotes (e.g., `'*'`), whereas `String` values use double quotes.*

## 9. Loops and Logic
To follow the **DRY (Do Not Repeat Yourself)** principle, Java uses loops:
*   **`for` loop:** Best for running code a specific number of times (e.g., `for (int i=1; i<=10; i++)`).
*   **`while` loop:** Runs as long as a condition is true.
*   **Incrementing:**
    *   `i++` (**Post-increment**): Increments the value but returns the *old* value for the current operation.
    *   `++i` (**Pre-increment**): Increments the value and returns the *new* value immediately.

## 10. Practical Assignment
The lecture concludes with a challenge to print a star pattern using **nested loops**:
```text
*
**
***
****
```
This requires an outer loop for lines and an inner loop to print the characters on the same line using `System.out.print`.