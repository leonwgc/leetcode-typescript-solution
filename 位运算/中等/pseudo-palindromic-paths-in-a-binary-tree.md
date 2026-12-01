# 1457. 二叉树中的伪回文路径

位运算 · 中等　|　[力扣原题](https://leetcode.cn/problems/pseudo-palindromic-paths-in-a-binary-tree/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一棵二叉树，每个节点的值为 1 到 9 。我们称二叉树中的一条路径是 「<strong>伪回文</strong>」的，当它满足：路径经过的所有节点值的排列中，存在一个回文序列。</p>

<p>请你返回从根到叶子节点的所有路径中&nbsp;<strong>伪回文&nbsp;</strong>路径的数目。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1400-1499/1457.Pseudo-Palindromic%20Paths%20in%20a%20Binary%20Tree/images/palindromic_paths_1.png" style="height: 201px; width: 300px;" /></p>

<pre>
<strong>输入：</strong>root = [2,3,1,3,1,null,1]
<strong>输出：</strong>2
<strong>解释：</strong>上图为给定的二叉树。总共有 3 条从根到叶子的路径：红色路径 [2,3,3] ，绿色路径 [2,1,1] 和路径 [2,3,1] 。
     在这些路径中，只有红色和绿色的路径是伪回文路径，因为红色路径 [2,3,3] 存在回文排列 [3,2,3] ，绿色路径 [2,1,1] 存在回文排列 [1,2,1] 。
</pre>

<p><strong>示例 2：</strong></p>

<p><strong><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1400-1499/1457.Pseudo-Palindromic%20Paths%20in%20a%20Binary%20Tree/images/palindromic_paths_2.png" style="height: 314px; width: 300px;" /></strong></p>

<pre>
<strong>输入：</strong>root = [2,1,1,1,3,null,null,null,null,null,1]
<strong>输出：</strong>1
<strong>解释：</strong>上图为给定二叉树。总共有 3 条从根到叶子的路径：绿色路径 [2,1,1] ，路径 [2,1,3,1] 和路径 [2,1] 。
     这些路径中只有绿色路径是伪回文路径，因为 [2,1,1] 存在回文排列 [1,2,1] 。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>root = [9]
<strong>输出：</strong>1
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>给定二叉树的节点数目在范围&nbsp;<code>[1, 10<sup>5</sup>]</code> 内</li>
    <li><code>1 &lt;= Node.val &lt;= 9</code></li>
</ul>

## 解题思路

**DFS + 位运算**

路径可重排成回文，当且仅当奇数次字符至多一个。节点值在 $1$～ $9$， $n\le 10^5$，用 $10$ 位掩码的异或记录奇偶。

走到叶子时若 $\textit{mask}$ 至多一位为 $1$（即 $\textit{mask}\&(\textit{mask}-1)=0$）则计一条。DFS 下传掩码，左右子树方案相加。

## 解题过程

一条路径是伪回文路径，当且仅当该路径经过的节点值的出现次数为奇数的数字为 $0$ 个或 $1$ 个。

由于二叉树节点值的范围为 $1$ 到 $9$，因此对于每一条从根到叶子的路径，我们可以用一个长度为 $10$ 的二进制数 $\textit{mask}$ 表示当前路径经过的节点值的出现状态，其中 $\textit{mask}$ 的第 $i$ 位为 $1$，表示当前路径上节点值 $i$ 的出现次数为奇数，否则表示其出现次数为偶数。那么，如果一条路径是伪回文路径，需要满足 $\textit{mask} \&(\textit{mask} - 1) = 0$，其中 $\&$ 表示按位与运算。

基于以上分析，我们可以使用深度优先搜索的方法计算路径数。我们定义一个函数 $\textit{dfs}(\textit{root}, \textit{mask})$，表示从当前 $\textit{root}$ 节点开始，且当前节点的状态为 $\textit{mask}$ 的所有伪回文路径的个数。那么答案就是 $\textit{dfs}(\textit{root}, 0)$。

函数 $\textit{dfs}(\textit{root}, \textit{mask})$ 的执行逻辑如下：

如果 $\textit{root}$ 为空，则返回 $0$；

否则，令 $\textit{mask} = \textit{mask} \oplus 2^{\textit{root}.\textit{val}}$，其中 $\oplus$ 表示按位异或运算。

如果 $\textit{root}$ 是叶子节点，那么如果 $\textit{mask} \&(\textit{mask} - 1) = 0$，返回 $1$，否则返回 $0$；

如果 $\textit{root}$ 不是叶子节点，返回 $\textit{dfs}(\textit{root}.\textit{left}, \textit{mask}) + \textit{dfs}(\textit{root}.\textit{right}, \textit{mask})$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是二叉树的节点数。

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

function pseudoPalindromicPaths(root: TreeNode | null): number {
    const dfs = (root: TreeNode | null, mask: number): number => {
        if (!root) {
            return 0;
        }
        mask ^= 1 << root.val;
        if (!root.left && !root.right) {
            return (mask & (mask - 1)) === 0 ? 1 : 0;
        }
        return dfs(root.left, mask) + dfs(root.right, mask);
    };
    return dfs(root, 0);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1400-1499/1457.Pseudo-Palindromic%20Paths%20in%20a%20Binary%20Tree/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
