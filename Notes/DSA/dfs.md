#  DFS  (Depth-First Search) 

DFS follows one branch as far as it can, then returns to try another branch. We'll use it to find a number in a **binary tree**, where each node can have a left child and a right child.


```mermaid
flowchart TD
    A["1"] -->|left| B["2"]
    A -->|right| C["3"]
    B -->|left| D["4"]
```

## 1. How to think about one call

Imagine you're looking for **3**. At each node, ask these questions in order.

1. **Is this spot empty?** If the node is `null`, return `null` right away. This is the base case for a missing child.
2. **Is this the number I want?** If it matches, return the node.
3. **Can I find it on the left?** Let a recursive call search the entire left branch. If it finds a node, pass that node back. Otherwise, search the right branch and return whatever it finds.

## 2. Java example

``` java 
class TreeDfs {
    static class Node {
        int value;
        Node left;
        Node right;

        Node(int value) {
            this.value = value;
        }
    }

    static Node find(Node node, int target) {
        if (node == null) {
            return null;
        }

        if (node.value == target) {
            return node;
        }

        Node foundOnLeft = find(node.left, target);
        if (foundOnLeft != null) {
            return foundOnLeft;
        }

        return find(node.right, target);
    }

    public static void main(String[] args) {
        Node root = new Node(1);
        root.left = new Node(2);
        root.right = new Node(3);
        root.left.left = new Node(4);

        Node result = find(root, 3);
        if (result != null) {
            System.out.println(result.value); // Prints 3
        }
    }
}
```

## 3. Trace the search for 3

1. Start at **1**. It calls `find` on **2** and waits for that call to finish.
2. **2** tries **4**. Both of **4**'s children are empty, so **4** returns `null`. **2** then tries its own right child, which is empty too, and returns `null`.
3. Back at **1**, `foundOnLeft` is now `null`. **1** searches its right branch, finds **3**, and returns that node to `main`.

> [!tip]  
> Read `foundOnLeft` as “the result of searching the whole left branch.” The next line runs only after that recursive call returns. Think of how Merge Sort finishes its left recursive call before moving on.

Try tracing the same code with **4** as the target. When the result reaches node **1**, which line runs next?

## 4. Key Takeaways

1. **Go deep, then come back.** DFS explores one branch before trying another.

2. **Each recursive call has its own current node.** The caller waits while the deeper call runs, then continues from where it paused.

3. **Use a base case.** In this example, an empty child (`null`) ends that call and returns `null`.

4. **Pass the result back.** A call returns either the matching node or `null` if its entire branch has no match. Each caller passes a found node back toward `main`.

5. **Left first is a choice.** This code checks the current node, searches left, then searches right if needed. You can also write DFS to search right first.

6. **A leaf still gets checked.** A leaf has no children, but its value could be the target. Its child calls return `null` only if the leaf itself does not match.

## 5. Reference

[AlgoMonster — Depth First Search](https://algo.monster/problems/dfs_intro)