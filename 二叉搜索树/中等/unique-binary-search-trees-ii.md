# 95. 不同的二叉搜索树 II

二叉搜索树 · 中等　|　[力扣原题](https://leetcode.cn/problems/unique-binary-search-trees-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数 <code>n</code> ，请你生成并返回所有由 <code>n</code> 个节点组成且节点值从 <code>1</code> 到 <code>n</code> 互不相同的不同 <strong>二叉搜索树</strong><em> </em>。可以按 <strong>任意顺序</strong> 返回答案。</p>

<p> </p>

<div class="original__bRMd">
<div>
<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0000-0099/0095.Unique%20Binary%20Search%20Trees%20II/images/uniquebstn3.jpg" style="width: 600px; height: 148px;" />
<pre>
<strong>输入：</strong>n = 3
<strong>输出：</strong>[[1,null,2,null,3],[1,null,3,2],[2,1,3],[3,1,null,null,2],[3,2,null,1]]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 1
<strong>输出：</strong>[[1]]
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= n <= 8</code></li>
</ul>
</div>
</div>

## 解题思路

**DFS**

要枚举 $1..n$ 能构成的全部二叉搜索树。一旦选定根 $v$，左子树只能用 $[1, v-1]$，右子树只能用 $[v+1, n]$，左右彼此独立。因此可以按区间切分：枚举根，递归生成左右所有形态，再做笛卡尔积；空区间对应一棵空树。

$n \le 8$，卡特兰数不大，直接搜索即可。

## 解题过程

我们设计一个函数 $\textit{dfs}(i, j)$，返回由 $[i, j]$ 组成的所有可行的二叉搜索树，那么答案就是 $\textit{dfs}(1, n)$。

函数 $\textit{dfs}(i, j)$ 的执行步骤如下：

1. 如果 $i > j$，那么说明此时没有数字可以构成二叉搜索树，返回由一个空节点组成的列表。
2. 如果 $i \leq j$，那么我们枚举 $[i, j]$ 中的数字 $v$ 作为根节点，那么根节点 $v$ 的左子树由 $[i, v - 1]$ 组成，右子树由 $[v + 1, j]$ 组成，最后将左右子树的所有组合笛卡尔积，即 $\textit{left} \times \textit{right}$，加上根节点 $v$，得到以 $v$ 为根节点的所有二叉搜索树。

时间复杂度 $O(n \times G(n))$，空间复杂度 $O(n \times G(n))$。其中 $G(n)$ 是卡特兰数。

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

function generateTrees(n: number): Array<TreeNode | null> {
    const dfs = (i: number, j: number): Array<TreeNode | null> => {
        if (i > j) {
            return [null];
        }
        const ans: Array<TreeNode | null> = [];
        for (let v = i; v <= j; ++v) {
            const left = dfs(i, v - 1);
            const right = dfs(v + 1, j);
            for (const l of left) {
                for (const r of right) {
                    ans.push(new TreeNode(v, l, r));
                }
            }
        }
        return ans;
    };
    return dfs(1, n);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0095.Unique%20Binary%20Search%20Trees%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
