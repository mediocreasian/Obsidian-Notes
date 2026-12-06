# Divide & Conquer Algorithm

**Tags:** #DSA #Algorithms #DivideAndConquer #Recursion #Java

## 1. Overview

**Divide & Conquer** is an algorithmic technique that solves a large problem by breaking it into smaller subproblems, solving those subproblems, and using their results to solve the original problem.

Instead of attempting to solve the entire problem at once, we recursively break it down into smaller, more manageable pieces.

Divide & Conquer consists of three main steps:

1. **Divide** — Break the original problem into smaller subproblems.
    
2. **Conquer** — Solve each subproblem, usually through recursion.
    
3. **Combine** — Use the solutions of the subproblems to produce the final result.
    

The process continues until we reach a **Base Case**, where the problem is small enough to solve directly.

## 2. How Divide & Conquer Works

Imagine we have the following unsorted array:

`[8, 3, 5, 1]`

Suppose our objective is to sort the array using Merge Sort.

### Step 1: Divide

We split the array into two smaller arrays.

```
          [8, 3, 5, 1]
           /       \
       [8, 3]     [5, 1]
        /  \       /  \
      [8]  [3]   [5]  [1]
```

Each array is recursively divided until it contains only one element.

### Step 2: Conquer

An array containing one element is already sorted.

This is our **Base Case**.

```
[8]    [3]    [5]    [1]
```

There is no need to divide further.

### Step 3: Combine

Now we merge the sorted subarrays back together.

```
      [8]  [3]    [5]  [1]
        \  /        \  /
       [3, 8]      [1, 5]
           \        /
          [1, 3, 5, 8]
```

The final result is a sorted array.

**Important:** The dividing process itself does not sort the elements. The sorting happens when we merge the smaller sorted arrays.

## 3. Relationship Between Recursion and Divide & Conquer

Recursion is a programming technique where a method calls itself.

Divide & Conquer is an algorithm design strategy that frequently uses recursion.

However, **recursion and Divide & Conquer are not the same thing**.

- Recursion describes _how_ a method repeatedly calls itself.
    
- Divide & Conquer describes _how_ a problem is broken into smaller subproblems and solved.
    

For example, Merge Sort uses recursion to repeatedly divide an array into smaller arrays.

Each recursive call processes a smaller portion of the original problem.

### Base Case

A base case is the condition that stops recursion.

Without a base case, recursive calls may continue until the program encounters a `StackOverflowError`.

In Merge Sort, the base case occurs when an array contains zero or one element.

```
if (array.length <= 1) {
    return;
}
```

At this point, the array is already sorted.

## 4. Common Divide & Conquer Algorithms

|Algorithm|Divide & Conquer Approach|Time Complexity|
|---|---|---|
|Binary Search|Eliminate half of the search range|O(log n)|
|Merge Sort|Divide into halves and merge sorted results|O(n log n)|
|Quick Sort|Partition around a pivot and sort partitions|O(n log n) average|
|Maximum Subarray (classic D&C)|Solve left, right and crossing subarrays|O(n log n)|

### Binary Search

Binary Search works on a sorted array.

Instead of checking every element, it compares the target against the middle element and eliminates half of the remaining search range.

Unlike Merge Sort, Binary Search only needs to explore **one subproblem** at each step.

### Merge Sort

Merge Sort divides the array into two halves, recursively sorts both halves, and merges the results.

### Quick Sort

Quick Sort selects a pivot and partitions the array so that smaller elements appear on one side and larger elements on the other.

It then recursively sorts the partitions.

Unlike Merge Sort, Quick Sort generally does not require a separate merging phase.

## 5. Time Complexity

Divide & Conquer algorithms often reduce the amount of work required to solve a problem, but their performance depends on how the problem is divided and combined.

For example:

**Binary Search — O(log n)**

Each step reduces the remaining search range by approximately half.

```
16 elements
 8 elements
 4 elements
 2 elements
 1 element
```

**Merge Sort — O(n log n)**

Merge Sort repeatedly divides the array into halves.

- Dividing creates approximately `log₂(n)` levels.
    
- Merging all elements across each level requires `O(n)` work.
    

Therefore, the total time complexity is `O(n log n)`.

**Quick Sort**

- Best/Average Case: `O(n log n)`
    
- Worst Case: `O(n²)` when partitions are highly unbalanced.
    

Not every Divide & Conquer algorithm is automatically faster than an iterative solution.

## 6. Advantages and Disadvantages

### Advantages

- Breaks complicated problems into smaller, manageable problems.
    
- Often produces efficient algorithms.
    
- Naturally works with recursion.
    
- Independent subproblems may be processed in parallel.
    

### Disadvantages

- Recursive calls introduce overhead.
    
- Some algorithms require additional memory.
    
- Poor division strategies can reduce performance.
    
- Understanding the recursive execution flow can initially be difficult.
    

## 7. How to Approach Divide & Conquer Problems

When encountering a problem that might use Divide & Conquer, ask yourself:

1. **Can I divide the problem?** Can the original input be split into smaller problems?
    
2. **What is the base case?** At what point can I solve the problem directly?
    
3. **How do I conquer the subproblems?** Do I recursively solve both halves or only one?
    
4. **Do I need to combine the results?** Does the algorithm require merging or comparing the subproblem results?
    
5. **What is the time complexity?** How many recursive levels are created, and how much work happens at each level?
    

## 8. Java Code Example — Binary Search

Binary Search is a good starting point because it demonstrates Divide & Conquer without requiring a complicated merging process.

**Problem:** Given a sorted array, find the index of a target number.

``` java
public class BinarySearch {

    public static int binarySearch(
            int[] arr, int left, int right, int target) {

        // Base Case: Search range is empty
        if (left > right) {
            return -1;
        }

        // Find the middle index
        int mid = left + (right - left) / 2;

        // Target found
        if (arr[mid] == target) {
            return mid;
        }

        // Target is smaller: Search left half
        if (target < arr[mid]) {
            return binarySearch(arr, left, mid - 1, target);
        }

        // Target is larger: Search right half
        return binarySearch(arr, mid + 1, right, target);
    }

    public static void main(String[] args) {

        int[] numbers = {1, 3, 5, 7, 9, 11, 13};

        int target = 9;

        int result = binarySearch(
            numbers, 0, numbers.length - 1, target
        );

        System.out.println("Index: " + result);
    }
}
```

### Walkthrough

Given:

```
Array:  [1, 3, 5, 7, 9, 11, 13]
Index:   0  1  2  3  4   5   6

Target = 9
```

**First recursive call:**

```
left = 0
right = 6
mid = 3

arr[3] = 7
```

Since `9 > 7`, we eliminate the left half, including index 3.

**Second recursive call:**

```
left = 4
right = 6
mid = 5

arr[5] = 11
```

Since `9 < 11`, we eliminate the right half, including index 5.

**Third recursive call:**

```
left = 4
right = 4
mid = 4

arr[4] = 9
```

Target found!

```
Output: Index: 4
```

### Identifying the Divide & Conquer Steps

|Step|Implementation|
|---|---|
|Divide|Calculate `mid` to split the search range|
|Conquer|Recursively search the relevant half|
|Combine|No merging required; return the result|
|Base Case|Target found, or `left > right`|

**Time Complexity:** `O(log n)`

**Space Complexity:** `O(log n)` due to the recursive call stack.

## 9. Key Takeaways

1. Divide & Conquer breaks a large problem into smaller subproblems.

2. The three main stages are **Divide, Conquer and Combine**.

3. Recursion is commonly used to implement Divide & Conquer.

4. Every recursive algorithm needs a base case.

5. Not every Divide & Conquer algorithm needs an explicit merging phase.

6. Binary Search, Merge Sort and Quick Sort are common examples.

7. Understanding how the input becomes smaller with each recursive call is essential.

**Reference:** [GeeksforGeeks — Introduction to Divide and Conquer Algorithm](https://www.geeksforgeeks.org/dsa/introduction-to-divide-and-conquer-algorithm/)