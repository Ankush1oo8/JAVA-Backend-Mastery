# Backend Mastery: Lecture 1 – Java & JVM Deep Dive

## 1. Course Introduction
The **Backend Mastery** series is designed for serious engineers looking to move beyond basic HTML, CSS, and JavaScript. The focus is on **industry-standard practices**, including:
*   Writing scalable code and unit/functional testing.
*   **Deployment** and **CI/CD pipelines**.
*   Cloud computing and handling **Big Data** (Stream data, LLMs like ChatGPT).
*   **System Design** for high-scale environments.

## 2. Why Java for Backend?
Java is selected as the primary language for several reasons:
*   **Object-Oriented Programming (OOP):** It provides a robust framework of classes and objects that model real-world entities.
*   **Depth of Understanding:** Unlike Python or JavaScript, which are highly abstracted, Java allows developers to see "under the hood" of how things work.
*   **Evolution:** Since **Java 8**, the language has evolved significantly, introducing powerful features like **CompletableFutures, Fork-Join, and Parallel Processing**.
*   **Versatility:** It sits in the "sweet spot" between low-level and high-level languages.
*   *Note: The course may explore Rust later for specific memory management benefits.*

## 3. The Java Execution Process
Java is unique because it is both a **compiled** and **interpreted** language.

### A. Compile Time
*   You write code in a `.java` file (e.g., `Source.java`).
*   The **Java Compiler (`javac`)**—which is a program itself—converts your high-level English-like code into **Bytecode**.
*   This results in a `.class` file.
*   **Error Checking:** The compiler scans the entire file for typos or syntax errors. If errors exist, the code will not run.

### B. Run Time
*   The Bytecode is fed into the **Java Virtual Machine (JVM)**.
*   The JVM converts Bytecode into **Machine Code (Binary/1s and 0s)** that the specific Operating System (Windows, Mac, Linux) understands.
*   **Platform Independence:** Because Bytecode is universal, you can run the same `.class` file on any machine as long as it has a JVM installed.

## 4. Understanding the JVM (Java Virtual Machine)
The JVM is a virtual "house" within your computer that manages specific resources (RAM, CPU, storage) in isolation from the rest of the system.

### Key Components of the JVM:
1.  **Class Loader:** Scans the **Class Path** to load, initialise, and link classes.
    *   **Loading:** Bringing the class into memory.
    *   **Initialising:** Setting default values for variables (e.g., setting a default car colour).
    *   **Linking:** Connecting the class to where it is used in the code.
2.  **Method Area:** A storage space for the metadata and code of all loaded classes.
3.  **JVM Language Stack:** Every **Thread** (a unit of workforce running instructions) has its own private stack.
    *   It stores **local variables** (e.g., integers used in a calculation).
4.  **PC (Program Counter) Registers:** Each thread has its own PC Register.
    *   It stores the **address of the current instruction** being executed so the thread knows where it is in the process.
5.  **JIT (Just-In-Time) Compiler:** An intelligent optimiser that identifies repeated code with the same output and prevents the system from re-processing it unnecessarily, saving CPU and RAM resources.

## 5. Performance and Safety
*   **Thread Safety:** The JVM provides an isolated environment where threads can run safely without interfering with outer system resources.
*   **Overhead:** Because the JVM acts as an intermediary, Java is slightly slower than languages like C++, but it gains **platform independence** in exchange.

## 6. Getting Started (Prerequisites)
To follow along with the course, you must set up the following:
*   **JDK (Java Development Kit):** Install version **8, 11, or 17** (any version above 8 is recommended).
*   **Verification:** Open a terminal and type `java -version` to ensure it is installed correctly.
*   **IDE/Editor:** Use **Visual Studio Code (VS Code)** or **IntelliJ IDEA** for writing code.

