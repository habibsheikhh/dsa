# Intuition
The problem asks us to design an iterator that traverses a Binary Search Tree (BST) in **in-order** (sorted order).
The constraint is to achieve this with $O(h)$ memory, where $h$ is the height of the tree.

My intuition is to simulate the recursive in-order traversal (`Left -> Node -> Right`) using a **Stack**. The stack will always store the path to the current node being visited. By pushing all left children of a node, the top of the stack will always represent the next smallest element in the BST.

# Approach
1.  **Use a Stack:** We use a `stack<TreeNode*>` to keep track of the nodes we need to visit.
2.  **Helper Function `pushLeft`:** This function takes a node and pushes it and all of its left descendants onto the stack. This effectively finds the smallest element in that subtree.
3.  **Constructor:** We initialize the iterator by calling `pushLeft(root)`. This sets up the stack so the top is the smallest element in the entire tree.
4.  **`next()` Operation:**
    * The next element to return is always at the top of the stack.
    * Pop this node from the stack.
    * If this node has a **right child**, we call `pushLeft(node->right)`. This prepares the stack for the next sequence of smallest numbers (which lie in the left-most path of the right subtree).
    * Return the value of the popped node.
5.  **`hasNext()` Operation:** Simply checks if the stack is non-empty.

# Complexity
- Time complexity:
    * `hasNext()`: $$O(1)$$
    * `next()`: **Amortized** $$O(1)$$. Although a single `next` call might trigger a `while` loop in `pushLeft`, every node is pushed and popped exactly once across the entire traversal. Thus, $N$ operations take $O(N)$ time, averaging $O(1)$ per operation.

- Space complexity:
$$O(h)$$
The stack stores the path from the root to the current leaf. In the worst case (skewed tree), $h = n$. In a balanced tree, $h = \log n$.

# Code
```cpp []
/**
 * Definition for a binary tree node.
 * struct TreeNode {
 * int val;
 * TreeNode *left;
 * TreeNode *right;
 * TreeNode() : val(0), left(nullptr), right(nullptr) {}
 * TreeNode(int x) : val(x), left(nullptr), right(nullptr) {}
 * TreeNode(int x, TreeNode *left, TreeNode *right) : val(x), left(left), right(right) {}
 * };
 */
class BSTIterator {
private:
    stack<TreeNode*> st;

    // Helper to push the node and all its left children
    void pushLeft(TreeNode* root) {
        while (root) {
            st.push(root);
            root = root->left;
        }
    }

public:
    BSTIterator(TreeNode* root) {
        // Initialize by pushing the leftmost path of the root
        pushLeft(root);
    }
    
    int next() {
        // The top of the stack is the next smallest element
        TreeNode* ans = st.top();
        st.pop();
        
        // If the node has a right child, process its leftmost path
        if (ans->right) {
            pushLeft(ans->right);
        }
        
        return ans->val;
    }
    
    bool hasNext() {
        return !st.empty();
    }
};

/**
 * Your BSTIterator object will be instantiated and called as such:
 * BSTIterator* obj = new BSTIterator(root);
 * int param_1 = obj->next();
 * bool param_2 = obj->hasNext();
 */