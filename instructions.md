# Project - SortingAlgorithms.java

> "Insertion sort walked into a bar... and carefully finds its place between two other patrons"

---

## Overview
This project builds upon our understanding of sorting algorithms, menus, and data structure manipulation. We'll create a menu-driven program that allows users to analyze different sorting algorithms like **Bubble Sort**, **Insertion Sort**, and **Selection Sort**.

---

## Key Requirements
By the end of this project, your program should allow for the following functionality:

* **Main Menu:** Allow the user to choose their preferred sorting method with a main menu. This menu should also clear the console screen upon making each selection.
* **Input Validation:** Validate user input, including the following:
    * Ensuring the array/list size is a **positive integer**.
    * Validating that the **minimum range is less than the maximum range** for the random values.
    * Handling invalid menu selections gracefully (e.g., using `try-catch` for `InputMismatchException`).
* **Data Generation:** Generate an array or `ArrayList` of integer values, and allow the user to change both the number and range of those values.
* **Bubble Sort:** Perform a Bubble Sort correctly and efficiently. (Note: this will only be required to work, as it has already been graded).
* **Insertion Sort:** Perform an Insertion Sort correctly and efficiently.
* **Selection Sort:** Perform a Selection Sort correctly and efficiently.
* **Performance Metrics:** Display the following for each sort:
    * The total number of **loop executions**.
    * The number of **"sorting actions"** (swaps, shifts, or assignments).
    * The **time (in seconds)** it took for the algorithm to complete.

---

## Submission Guidelines
Please submit your files by pushing all changes to your assigned Git repository. Your project submission should consist of **4 Java files**:

1.  `LastNameMenu.java` – The main program file containing the `public static void main` method, user interface, and data generation logic.
2.  `BubbleSort.java` – Logic for the Bubble Sort implementation.
3.  `InsertionSort.java` – Logic for the Insertion Sort implementation.
4.  `SelectionSort.java` – Logic for the Selection Sort implementation.

**Additionally, include:**
* At least **three screenshots** of terminal output from your own testing. Include them in a folder labeled **"Screenshots"**.

---

## Specification Grade Criteria
This project has a total of **35 points** (5 points for each specification listed above).

| Score | Problem Solving |
| :--- | :--- |
| **5** | Response gives evidence of a complete understanding of the problem; is fully developed; is clearly communicated. |
| **4** | Response gives evidence of a clear understanding of the problem but contains minor errors or is not fully communicated. |
| **3** | Response gives evidence of a reasonable approach but indicates gaps in conceptual understanding. Explanations are incomplete, vague, or muddled. |
| **2** | Response gives some evidence of problem understanding but contains major programming or reasoning errors. |
| **1** | No response or response is completely incorrect or irrelevant. |
