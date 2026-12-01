# 669. 修剪二叉搜索树

二叉搜索树 · 中等　|　[力扣原题](https://leetcode.cn/problems/trim-a-binary-search-tree/)　|　[返回本类目录](../README.md)

## 题目

<p>给你二叉搜索树的根节点 <code>root</code> ，同时给定最小边界<code>low</code> 和最大边界 <code>high</code>。通过修剪二叉搜索树，使得所有节点的值在<code>[low, high]</code>中。修剪树 <strong>不应该</strong>&nbsp;改变保留在树中的元素的相对结构 (即，如果没有被移除，原有的父代子代关系都应当保留)。 可以证明，存在&nbsp;<strong>唯一的答案</strong>&nbsp;。</p>

<p>所以结果应当返回修剪好的二叉搜索树的新的根节点。注意，根节点可能会根据给定的边界发生改变。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0600-0699/0669.Trim%20a%20Binary%20Search%20Tree/images/trim1.jpg" style="height: 126px; width: 450px;" />
<pre>
<strong>输入：</strong>root = [1,0,2], low = 1, high = 2
<strong>输出：</strong>[1,null,2]
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0600-0699/0669.Trim%20a%20Binary%20Search%20Tree/images/trim2.jpg" style="height: 277px; width: 450px;" />
<pre>
<strong>输入：</strong>root = [3,0,4,null,2,null,null,1], low = 1, high = 3
<strong>输出：</strong>[3,2,null,1]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>树中节点数在范围 <code>[1, 10<sup>4</sup>]</code> 内</li>
    <li><code>0 &lt;= Node.val &lt;= 10<sup>4</sup></code></li>
    <li>树中每个节点的值都是 <strong>唯一</strong> 的</li>
    <li>题目数据保证输入是一棵有效的二叉搜索树</li>
    <li><code>0 &lt;= low &lt;= high &lt;= 10<sup>4</sup></code></li>
</ul>

## 解题思路

**递归**

BST 中删掉不在 $[\textit{low},\textit{high}]$ 的节点并保持 BST。因有序，整棵左/右子树可一次性丢弃。

根偏大则答案全在左子树，偏小则全在右；落在区间内则递归修剪左右并接回。

## 解题过程

判断 `root.val` 与 $\textit{low}$ 和 $\textit{high}$ 的大小关系：

- 若 `root.val` 大于 $\textit{high}$，说明当前 `root` 节点与其右子树所有节点的值均大于 $\textit{high}$，那么递归修剪 `root.left` 即可；
- 若 `root.val` 小于 $\textit{low}$，说明当前 `root` 节点与其左子树所有节点的值均小于 $\textit{low}$，那么递归修剪 `root.right` 即可；
- 若 `root.val` 在 `[low, high]` 之间，说明当前 `root` 应该保留，递归修剪 `root.left`, `root.right`，并且返回 `root`。

递归的终止条件是 `root` 节点为空。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是二叉搜索树的节点个数。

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

function trimBST(root: TreeNode | null, low: number, high: number): TreeNode | null {
    const dfs = (root: TreeNode | null) => {
        if (root == null) {
            return root;
        }
        const { val, left, right } = root;
        if (val < low || val > high) {
            return dfs(left) || dfs(right);
        }
        root.left = dfs(left);
        root.right = dfs(right);
        return root;
    };
    return dfs(root);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0669.Trim%20a%20Binary%20Search%20Tree/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
