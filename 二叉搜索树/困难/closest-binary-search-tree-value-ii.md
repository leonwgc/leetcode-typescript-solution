# 272. 最接近的二叉搜索树值 II

二叉搜索树 · 困难 · 会员题　|　[力扣原题](https://leetcode.cn/problems/closest-binary-search-tree-value-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给定二叉搜索树的根&nbsp;<code>root</code>&nbsp;、一个目标值&nbsp;<code>target</code>&nbsp;和一个整数&nbsp;<code>k</code>&nbsp;，返回BST中最接近目标的 <code>k</code> 个值。你可以按 <strong>任意顺序</strong> 返回答案。</p>

<p>题目&nbsp;<strong>保证</strong>&nbsp;该二叉搜索树中只会存在一种&nbsp;k 个值集合最接近&nbsp;<code>target</code></p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0200-0299/0272.Closest%20Binary%20Search%20Tree%20Value%20II/images/closest1-1-tree.jpg" /></p>

<pre>
<strong>输入:</strong> root = [4,2,5,1,3]，目标值 = 3.714286，且 <em>k</em> = 2
<strong>输出:</strong> [4,3]</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入:</strong> root = [1], target = 0.000000, k = 1
<strong>输出:</strong> [1]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>二叉树的节点总数为&nbsp;<code>n</code></li>
    <li><code>1 &lt;= k &lt;= n &lt;= 10<sup>4</sup></code></li>
    <li><code>0 &lt;= Node.val &lt;= 10<sup>9</sup></code></li>
    <li><code>-10<sup>9</sup>&nbsp;&lt;= target &lt;= 10<sup>9</sup></code></li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong>假设该二叉搜索树是平衡的，请问您是否能在小于&nbsp;<code>O(n)</code>（&nbsp;<code>n = total nodes</code>&nbsp;）的时间复杂度内解决该问题呢？</p>

## 解题思路

**二叉搜索树中序遍历**

搜索树的中序结果是有序数组，距目标最近的 k 个元素可由目标两侧的邻居合并得到。

## 解题过程

迭代中序得到序列，再二分找到第一个不小于目标的位置。每次在左右指针中选择距离较小的一边并向外移动。

## TypeScript 答案

```ts
function closestKValues(root: TreeNode | null, target: number, k: number): number[] {
    const a: number[] = [],
        stack: TreeNode[] = [];
    while (root || stack.length) {
        while (root) {
            stack.push(root);
            root = root.left;
        }
        root = stack.pop()!;
        a.push(root.val);
        root = root.right;
    }
    let r = lowerBound(a, target),
        l = r - 1;
    const ans: number[] = [];
    while (ans.length < k) {
        if (r === a.length || (l >= 0 && target - a[l] <= a[r] - target)) ans.push(a[l--]);
        else ans.push(a[r++]);
    }
    return ans;
}
function lowerBound(a: number[], value: number): number {
    let l = 0,
        r = a.length;
    while (l < r) {
        const m = (l + r) >>> 1;
        if (a[m] < value) l = m + 1;
        else r = m;
    }
    return l;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0200-0299/0272.Closest%20Binary%20Search%20Tree%20Value%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
