# BFS (Breadth-First Search) 

Tags: #Algorithms #BFS #Graph #Tree #Java #DataStructures

## 1. What is BFS?

Breadth-First Search (BFS) is a traversal algorithm that explores a tree or graph level by level, rather than exploring one branch completely before moving to another.

The key difference between BFS and DFS is:

- DFS (Depth-First Search): Explores as deeply as possible before backtracking.
    
- BFS (Breadth-First Search): Explores all nodes at the current level before moving to the next level.
    

BFS typically uses a Queue (FIFO — First In, First Out) to keep track of which node should be visited next.

## 2. Visualizing BFS

![615](data:image/svg+xml;charset=utf-8,%3Csvg%20font-family%3D%22-apple-system-body%2C%20ui-sans-serif%2C%20-apple-system%2C%20system-ui%2C%20%26quot%3BSegoe%20UI%26quot%3B%2C%20Helvetica%2C%20%26quot%3BApple%20Color%20Emoji%26quot%3B%2C%20Arial%2C%20sans-serif%2C%20%26quot%3BSegoe%20UI%20Emoji%26quot%3B%2C%20%26quot%3BSegoe%20UI%20Symbol%26quot%3B%22%20font-weight%3D%22400%22%20data-d-component%3D%22svg%22%20fill%3D%22currentColor%22%20style%3D%22color%3Argb\(237%2C%20237%2C%20237\)%22%20viewBox%3D%220%200%20340%20205%22%20width%3D%22100%25%22%20xmlns%3D%22http%3A%2F%2Fwww.w3.org%2F2000%2Fsvg%22%3E%3Cline%20x1%3D%22170%22%20y1%3D%2230%22%20x2%3D%2290%22%20y2%3D%2295%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20opacity%3D%22.35%22%2F%3E%3Cline%20x1%3D%22170%22%20y1%3D%2230%22%20x2%3D%22250%22%20y2%3D%2295%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20opacity%3D%22.35%22%2F%3E%3Cline%20x1%3D%2290%22%20y1%3D%2295%22%20x2%3D%2245%22%20y2%3D%22165%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20opacity%3D%22.35%22%2F%3E%3Cline%20x1%3D%2290%22%20y1%3D%2295%22%20x2%3D%22130%22%20y2%3D%22165%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20opacity%3D%22.35%22%2F%3E%3Cline%20x1%3D%22250%22%20y1%3D%2295%22%20x2%3D%22210%22%20y2%3D%22165%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20opacity%3D%22.35%22%2F%3E%3Cline%20x1%3D%22250%22%20y1%3D%2295%22%20x2%3D%22295%22%20y2%3D%22165%22%20stroke%3D%22currentColor%22%20stroke-width%3D%221.8%22%20opacity%3D%22.35%22%2F%3E%3Ccircle%20cx%3D%22170%22%20cy%3D%2230%22%20r%3D%2221%22%20fill%3D%22%232563eb%22%2F%3E%3Ctext%20x%3D%22170%22%20y%3D%2235%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%3EA%3C%2Ftext%3E%3Ccircle%20cx%3D%2290%22%20cy%3D%2295%22%20r%3D%2221%22%20fill%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%2290%22%20y%3D%22100%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%3EB%3C%2Ftext%3E%3Ccircle%20cx%3D%22250%22%20cy%3D%2295%22%20r%3D%2221%22%20fill%3D%22%230d9488%22%2F%3E%3Ctext%20x%3D%22250%22%20y%3D%22100%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%3EC%3C%2Ftext%3E%3Ccircle%20cx%3D%2245%22%20cy%3D%22165%22%20r%3D%2221%22%20fill%3D%22%23b7791f%22%2F%3E%3Ctext%20x%3D%2245%22%20y%3D%22170%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%3ED%3C%2Ftext%3E%3Ccircle%20cx%3D%22130%22%20cy%3D%22165%22%20r%3D%2221%22%20fill%3D%22%23b7791f%22%2F%3E%3Ctext%20x%3D%22130%22%20y%3D%22170%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%3EE%3C%2Ftext%3E%3Ccircle%20cx%3D%22210%22%20cy%3D%22165%22%20r%3D%2221%22%20fill%3D%22%23b7791f%22%2F%3E%3Ctext%20x%3D%22210%22%20y%3D%22170%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%3EF%3C%2Ftext%3E%3Ccircle%20cx%3D%22295%22%20cy%3D%22165%22%20r%3D%2221%22%20fill%3D%22%23b7791f%22%2F%3E%3Ctext%20x%3D%22295%22%20y%3D%22170%22%20fill%3D%22white%22%20text-anchor%3D%22middle%22%20font-size%3D%2215%22%20font-weight%3D%22600%22%3EG%3C%2Ftext%3E%3Ctext%20x%3D%22205%22%20y%3D%2225%22%20fill%3D%22currentColor%22%20font-size%3D%2211%22%20opacity%3D%22.7%22%3ELevel%200%3C%2Ftext%3E%3Ctext%20x%3D%22282%22%20y%3D%2294%22%20fill%3D%22currentColor%22%20font-size%3D%2211%22%20opacity%3D%22.7%22%3ELevel%201%3C%2Ftext%3E%3Ctext%20x%3D%2210%22%20y%3D%22202%22%20fill%3D%22currentColor%22%20font-size%3D%2211%22%20opacity%3D%22.7%22%3ELevel%202%3C%2Ftext%3E%3C%2Fsvg%3E)
BFS traversal order:

`A → B → C → D → E → F → G`

Notice how BFS visits both `B` and `C` before exploring their children.

## 3. Java BFS Example

This follows the queue-based approach from the [AlgoMonster BFS Introduction](https://algo.monster/problems/bfs_intro?utm_source=chatgpt.com).

AlgoMonster

``` java

import java.util.ArrayDeque;
import java.util.Queue;

public class BFSExample {

    static class TreeNode {
        int value;
        TreeNode left;
        TreeNode right;

        TreeNode(int value) {
            this.value = value;
        }
    }

    public static void bfs(TreeNode root) {
        if (root == null) {
            return;
        }

        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);

        while (!queue.isEmpty()) {
            TreeNode current = queue.poll();

            System.out.print(current.value + " ");

            if (current.left != null) {
                queue.offer(current.left);
            }

            if (current.right != null) {
                queue.offer(current.right);
            }
        }
    }

    public static void main(String[] args) {
        TreeNode root = new TreeNode(1);

        root.left = new TreeNode(2);
        root.right = new TreeNode(3);

        root.left.left = new TreeNode(4);
        root.left.right = new TreeNode(5);

        root.right.left = new TreeNode(6);
        root.right.right = new TreeNode(7);

        bfs(root);
    }
}
```

Output:

```
1 2 3 4 5 6 7
```

## 4. Understanding the Java Code

There are three important operations:

|Operation|Purpose|
|---|---|
|`queue.offer(node)`|Adds a node to the back of the queue|
|`queue.poll()`|Removes and returns the front node|
|`queue.isEmpty()`|Checks whether there are nodes left to process|

The algorithm works by removing the first node from the queue, processing it, and adding its children to the back of the queue.


## 5. Time and Space Complexity

For a tree with `N` nodes:

- Time Complexity: O(N) — Every node is visited once.
    
- Space Complexity: O(N) — The queue may hold multiple nodes at the same time, potentially proportional to the number of nodes.
    

## 6. BFS vs DFS

|BFS|DFS|
|---|---|
|Uses a Queue|Uses a Stack or recursion|
|Explores level by level|Explores branch by branch|
|Useful for finding the shallowest matching node|Useful for exploring deep paths|
|O(N) time on trees|O(N) time on trees|

## 7. Key Takeaways

The basic BFS pattern is:

1. Add the root node to the queue.
    
2. While the queue is not empty, remove the front node.
    
3. Process the removed node.
    
4. Add its children to the queue.
    
5. Repeat until the queue is empty.
    

Remember: BFS uses a Queue because FIFO ensures that nodes discovered earlier are processed first.
