# 513. 找树左下角的值

深度优先搜索 · 中等　|　[力扣原题](https://leetcode.cn/problems/find-bottom-left-tree-value/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个二叉树的 <strong>根节点</strong> <code>root</code>。</p>

<p>请找出该二叉树的&nbsp;<strong>最底层&nbsp;最左边&nbsp;</strong>节点的值。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0500-0599/0513.Find%20Bottom%20Left%20Tree%20Value/images/tree1.jpg" style="width: 182px; " /></p>

<pre>
<strong>输入：</strong>root = [2,1,3]
<strong>输出：</strong>1
<strong>解释</strong><strong>：</strong>最后一行是 [1, 3]，因此最左边的值是 1。
</pre>

<p><strong>示例 2:</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0500-0599/0513.Find%20Bottom%20Left%20Tree%20Value/images/tree2.jpg" style="width: 242px; " /><strong> </strong></p>

<pre>
<strong>输入：</strong>[1,2,3,4,null,5,6,null,null,7]
<strong>输出：</strong>7
<strong>解释：</strong>最后一层只有节点 7。</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li>二叉树的节点个数的范围是 <code>[1, 10<sup>4</sup>]</code></li>
    <li><meta charset="UTF-8" /><code>-2<sup>31</sup>&nbsp;&lt;= Node.val &lt;= 2<sup>31</sup>&nbsp;- 1</code>&nbsp;</li>
</ul>

## 解题思路

**DFS**

BFS 需要 $O(w)$ 队列。若改为 DFS，只需沿树高记录「首次达到的更大深度」。

先左后右的先序会先碰到每一层最左节点；仅当深度刷新最大值时更新答案。额外空间降为递归栈，结果与层序一致。

## 解题过程

DFS 先序遍历，找深度最大的，且第一次被遍历到的节点。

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

function findBottomLeftValue(root: TreeNode | null): number {
    let mx = 0;
    let ans = 0;

    function dfs(root, curr) {
        if (!root) {
            return;
        }
        dfs(root.left, curr + 1);
        dfs(root.right, curr + 1);
        if (mx < curr) {
            mx = curr;
            ans = root.val;
        }
    }
    dfs(root, 1);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0500-0599/0513.Find%20Bottom%20Left%20Tree%20Value/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
