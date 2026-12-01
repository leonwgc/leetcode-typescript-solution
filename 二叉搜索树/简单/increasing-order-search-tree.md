# 897. 递增顺序搜索树

二叉搜索树 · 简单　|　[力扣原题](https://leetcode.cn/problems/increasing-order-search-tree/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一棵二叉搜索树的<meta charset="UTF-8" />&nbsp;<code>root</code>&nbsp;，请你 <strong>按中序遍历</strong> 将其重新排列为一棵递增顺序搜索树，使树中最左边的节点成为树的根节点，并且每个节点没有左子节点，只有一个右子节点。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0897.Increasing%20Order%20Search%20Tree/images/ex1.jpg" style="height: 350px; width: 600px;" />
<pre>
<strong>输入：</strong>root = [5,3,6,2,4,null,8,1,null,null,null,7,9]
<strong>输出：</strong>[1,null,2,null,3,null,4,null,5,null,6,null,7,null,8,null,9]
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0897.Increasing%20Order%20Search%20Tree/images/ex2.jpg" style="height: 114px; width: 300px;" />
<pre>
<strong>输入：</strong>root = [5,1,7]
<strong>输出：</strong>[1,null,5,null,7]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>树中节点数的取值范围是 <code>[1, 100]</code></li>
    <li><code>0 &lt;= Node.val &lt;= 1000</code></li>
</ul>

## 解题思路

**DFS 中序遍历**

把二叉搜索树展成只有右孩子的递增链。中序恰好是递增序，结点至多 $100$ 个，中序时改指针即可，不必先收集再重建。

哑结点接在链头，访问到一个结点就接到 $\textit{prev}$ 右侧并清空左孩子，再继续中序。最后返回哑结点的右孩子。

## 解题过程

我们定义一个虚拟节点 $\textit{dummy}$，初始时 $\textit{dummy}$ 的右子节点指向根节点 $\textit{root}$，定义一个指针 $\textit{prev}$ 指向 $\textit{dummy}$。

我们对二叉搜索树进行中序遍历，遍历过程中，每遍历到一个节点，就将 $\textit{prev}$ 的右子节点指向它，然后将当前节点的左子节点置为空，再将当前节点赋值给 $\textit{prev}$，以便于下一次遍历。

遍历结束后，原二叉搜索树被修改成只有右子节点的单链表，我们再将虚拟节点 $\textit{dummy}$ 的右子节点返回即可。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为二叉搜索树的节点个数。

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

function increasingBST(root: TreeNode | null): TreeNode | null {
    const dummy = new TreeNode();
    let prev = dummy;
    const dfs = (root: TreeNode | null) => {
        if (!root) {
            return;
        }
        dfs(root.left);
        prev.right = root;
        root.left = null;
        prev = root;
        dfs(root.right);
    };
    dfs(root);
    return dummy.right;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0897.Increasing%20Order%20Search%20Tree/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
