# 面试题 04.02. 最小高度树

分治 · 简单　|　[力扣原题](https://leetcode.cn/problems/minimum-height-tree-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个有序整数数组，元素各不相同且按升序排列，编写一个算法，创建一棵高度最小的二叉搜索树。</p><strong>示例:</strong><pre>给定有序数组: [-10,-3,0,5,9],<br><br>一个可能的答案是：[0,-3,9,-10,null,5]，它可以表示下面这个高度平衡二叉搜索树：<br><br>          0 <br>         / &#92 <br>       -3   9 <br>       /   / <br>     -10  5 <br></pre>

## 解题思路

**递归**

有序数组要建成高度最小的二叉搜索树。若总把最小（或最大）元素作根，会退化成链，高度为 $n$。

高度最小当左右子树规模尽量接近，因此根应取区间中点，左右递归同样处理。

$\textit{dfs}(l,r)$ 在 $l>r$ 时返回空，否则以 $\textit{mid}=(l+r)//2$ 为根。中序恰好是原数组，故所得必为 BST，且每次对半分割，高度为 $\Theta(\log n)$。

## 解题过程

我们设计一个函数 $\textit{dfs}(l, r)$，表示构造出从 $l$ 到 $r$ 的子树，那么答案就是 $\textit{dfs}(0, \textit{len}(\textit{nums}) - 1)$。

函数 $\textit{dfs}(l, r)$ 的执行过程如下：

1. 如果 $l > r$，返回 $\textit{None}$。
2. 否则，我们计算出中间位置 $\textit{mid} = \frac{l + r}{2}$，然后构造出根节点，左子树为 $\textit{dfs}(l, \textit{mid} - 1)$，右子树为 $\textit{dfs}(\textit{mid} + 1, r)$。
3. 最后返回根节点。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组的长度。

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

function sortedArrayToBST(nums: number[]): TreeNode | null {
    const dfs = (l: number, r: number): TreeNode | null => {
        if (l > r) {
            return null;
        }
        const mid = (l + r) >> 1;
        return new TreeNode(nums[mid], dfs(l, mid - 1), dfs(mid + 1, r));
    };
    return dfs(0, nums.length - 1);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/04.02.Minimum%20Height%20Tree/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
