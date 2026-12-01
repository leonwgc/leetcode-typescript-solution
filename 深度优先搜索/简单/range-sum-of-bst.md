# 938. 二叉搜索树的范围和

深度优先搜索 · 简单　|　[力扣原题](https://leetcode.cn/problems/range-sum-of-bst/)　|　[返回本类目录](../README.md)

## 题目

<p>给定二叉搜索树的根结点 <code>root</code>，返回值位于范围 <em><code>[low, high]</code></em> 之间的所有结点的值的和。</p>

<p> </p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0900-0999/0938.Range%20Sum%20of%20BST/images/bst1.jpg" style="width: 400px; height: 222px;" />
<pre>
<strong>输入：</strong>root = [10,5,15,3,7,null,18], low = 7, high = 15
<strong>输出：</strong>32
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0900-0999/0938.Range%20Sum%20of%20BST/images/bst2.jpg" style="width: 400px; height: 335px;" />
<pre>
<strong>输入：</strong>root = [10,5,15,3,7,13,18,1,null,6], low = 6, high = 10
<strong>输出：</strong>23
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li>树中节点数目在范围 <code>[1, 2 * 10<sup>4</sup>]</code> 内</li>
    <li><code>1 <= Node.val <= 10<sup>5</sup></code></li>
    <li><code>1 <= low <= high <= 10<sup>5</sup></code></li>
    <li>所有 <code>Node.val</code> <strong>互不相同</strong></li>
</ul>

## 解题思路

**DFS**

求 BST 中落在 $[\textit{low},\textit{high}]$ 的结点值和。中序遍历整棵树可行，但可用有序性剪枝：当前值已 $\le \textit{low}$ 则左子树不必看，已 $\ge \textit{high}$ 则右子树不必看。递归累加落在区间内的结点。

## 解题过程

我们设计一个函数 $\textit{dfs}(\textit{root})$，表示求以 $\textit{root}$ 为根的子树中，值位于范围 $[\textit{low}, \textit{high}]$ 之间的所有结点的值的和。那么答案就是 $\textit{dfs}(\textit{root})$。

函数 $\textit{dfs}(\textit{root})$ 的执行逻辑如下：

- 如果 $\textit{root}$ 为空，返回 $0$。
- 如果 $\textit{root}$ 的值 $x$ 在范围 $[\textit{low}, \textit{high}]$ 之间，那么函数 $\textit{dfs}(\textit{root})$ 的初始答案就是 $x$，否则为 $0$。
- 如果 $x > \textit{low}$，说明 $\textit{root}$ 的左子树中可能有值在范围 $[\textit{low}, \textit{high}]$ 之间的结点，所以我们需要递归调用 $\textit{dfs}(\textit{root}.\textit{left})$，并将结果加到答案上。
- 如果 $x < \textit{high}$，说明 $\textit{root}$ 的右子树中可能有值在范围 $[\textit{low}, \textit{high}]$ 之间的结点，所以我们需要递归调用 $\textit{dfs}(\textit{root}.\textit{right})$，并将结果加到答案上。
- 最后返回答案。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是二叉搜索树的结点个数。

## TypeScript 答案

```ts
/**
 * Definition for a binary tree node.
 * class TreeNode {
 *     val: number
 *     left: TreeNode | null
 *     right: TreeNode | null
 *     constructor(val?: number, left?: TreeNode | null, right?: TreeNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *     }
 * }
 */

function rangeSumBST(root: TreeNode | null, low: number, high: number): number {
    const dfs = (root: TreeNode | null): number => {
        if (!root) {
            return 0;
        }
        const { val, left, right } = root;
        let ans = low <= val && val <= high ? val : 0;
        if (val > low) {
            ans += dfs(left);
        }
        if (val < high) {
            ans += dfs(right);
        }
        return ans;
    };
    return dfs(root);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0900-0999/0938.Range%20Sum%20of%20BST/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
