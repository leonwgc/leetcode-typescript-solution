# 1373. 二叉搜索子树的最大键值和

深度优先搜索 · 困难　|　[力扣原题](https://leetcode.cn/problems/maximum-sum-bst-in-binary-tree/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一棵以 <code>root</code> 为根的 <strong>二叉树</strong> ，请你返回 <strong>任意</strong> 二叉搜索子树的最大键值和。</p>

<p>二叉搜索树的定义如下：</p>

<ul>
    <li>任意节点的左子树中的键值都 <strong>小于</strong> 此节点的键值。</li>
    <li>任意节点的右子树中的键值都 <strong>大于</strong> 此节点的键值。</li>
    <li>任意节点的左子树和右子树都是二叉搜索树。</li>
</ul>

<p> </p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1300-1399/1373.Maximum%20Sum%20BST%20in%20Binary%20Tree/images/sample_1_1709.png" style="height: 250px; width: 320px;" /></p>

<pre>
<strong>输入：</strong>root = [1,4,3,2,4,2,5,null,null,null,null,null,null,4,6]
<strong>输出：</strong>20
<strong>解释：</strong>键值为 3 的子树是和最大的二叉搜索树。
</pre>

<p><strong>示例 2：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1300-1399/1373.Maximum%20Sum%20BST%20in%20Binary%20Tree/images/sample_2_1709.png" style="height: 180px; width: 134px;" /></p>

<pre>
<strong>输入：</strong>root = [4,3,null,1,2]
<strong>输出：</strong>2
<strong>解释：</strong>键值为 2 的单节点子树是和最大的二叉搜索树。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>root = [-4,-2,-5]
<strong>输出：</strong>0
<strong>解释：</strong>所有节点键值都为负数，和最大的二叉搜索树为空。
</pre>

<p><strong>示例 4：</strong></p>

<pre>
<strong>输入：</strong>root = [2,1,3]
<strong>输出：</strong>6
</pre>

<p><strong>示例 5：</strong></p>

<pre>
<strong>输入：</strong>root = [5,4,8,3,null,6,3]
<strong>输出：</strong>7
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li>每棵树有 <code>1</code> 到 <code>40000</code> 个节点。</li>
    <li>每个节点的键值在 <code>[-4 * 10^4 , 4 * 10^4]</code> 之间。</li>
</ul>

## 解题思路

**DFS**

求任意子树中，本身为 BST 的那些子树的最大节点和。自顶向下验证 BST 会对同一子树重复判断。后序返回四元组：是否为 BST、最小、最大、子树和。左右都是 BST 且 $l_{mx}<\textit{root}.\textit{val}<r_{mi}$ 时，当前树合法，用其和更新答案。空树视为合法，最小为正无穷、最大为负无穷。

## 解题过程

判断一棵树是否是二叉搜索树，需要满足以下四个条件：

- 左子树是二叉搜索树；
- 右子树是二叉搜索树；
- 左子树的最大值小于根节点的值；
- 右子树的最小值大于根节点的值。

因此，我们设计一个函数 $\textit{dfs}(\textit{root})$，函数的返回值是一个四元组 $(\textit{bst}, mi, mx, s)$，其中：

- 数字 $\textit{bst}$ 表示以 $\textit{root}$ 为根的树是否是二叉搜索树。如果是二叉搜索树，则 $\textit{bst} = 1$；否则 $\textit{bst} = 0$；
- 数字 $mi$ 表示以 $\textit{root}$ 为根的树的最小值；
- 数字 $mx$ 表示以 $\textit{root}$ 为根的树的最大值；
- 数字 $s$ 表示以 $\textit{root}$ 为根的树的所有节点的和。

函数 $\textit{dfs}(\textit{root})$ 的执行逻辑如下：

如果 $\textit{root}$ 为空节点，则返回 $(1, +\infty, -\infty, 0)$，表示空树是二叉搜索树，最小值和最大值分别为正无穷和负无穷，节点和为 $0$。

否则，递归计算 $\textit{root}$ 的左子树和右子树，分别得到 $(\textit{lbst}, \textit{lmi}, \textit{lmx}, ls)$ 和 $(\textit{rbst}, \textit{rmi}, \textit{rmx}, rs)$，然后判断 $\textit{root}$ 节点是否满足二叉搜索树的条件。

如果满足 $\textit{lbst} = 1$ 且 $\textit{rbst} = 1$ 且 $\textit{lmx} \lt \textit{root}.\textit{val} \lt \textit{rmi}$，则以 $\textit{root}$ 为根的树是二叉搜索树，节点和 $s= ls + rs + \textit{root}.\textit{val}$。我们更新答案 $\textit{ans} = \max(\textit{ans}, s)$，并返回 $(1, \min(\textit{lmi}, \textit{root}.\textit{val}), \max(\textit{rmx}, \textit{root}.\textit{val}), s)$。

否则，以 $\textit{root}$ 为根的树不是二叉搜索树，我们返回 $(0, 0, 0, 0)$。

我们在主函数中调用 $\textit{dfs}(\textit{root})$，执行完毕后，答案即为 $\textit{ans}$。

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

function maxSumBST(root: TreeNode | null): number {
    const inf = 1 << 30;
    let ans = 0;
    const dfs = (root: TreeNode | null): [boolean, number, number, number] => {
        if (!root) {
            return [true, inf, -inf, 0];
        }
        const [lbst, lmi, lmx, ls] = dfs(root.left);
        const [rbst, rmi, rmx, rs] = dfs(root.right);
        if (lbst && rbst && lmx < root.val && root.val < rmi) {
            const s = ls + rs + root.val;
            ans = Math.max(ans, s);
            return [true, Math.min(lmi, root.val), Math.max(rmx, root.val), s];
        }
        return [false, 0, 0, 0];
    };
    dfs(root);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1300-1399/1373.Maximum%20Sum%20BST%20in%20Binary%20Tree/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
