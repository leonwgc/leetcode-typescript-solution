# 429. N 叉树的层序遍历

树 · 中等　|　[力扣原题](https://leetcode.cn/problems/n-ary-tree-level-order-traversal/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个 N 叉树，返回其节点值的<em>层序遍历</em>。（即从左到右，逐层遍历）。</p>

<p>树的序列化输入是用层序遍历，每组子节点都由 null 值分隔（参见示例）。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0400-0499/0429.N-ary%20Tree%20Level%20Order%20Traversal/images/narytreeexample.png" style="width: 100%; max-width: 300px;" /></p>

<pre>
<strong>输入：</strong>root = [1,null,3,2,4,null,5,6]
<strong>输出：</strong>[[1],[3,2,4],[5,6]]
</pre>

<p><strong class="example">示例 2：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0400-0499/0429.N-ary%20Tree%20Level%20Order%20Traversal/images/sample_4_964.png" style="width: 296px; height: 241px;" /></p>

<pre>
<strong>输入：</strong>root = [1,null,2,3,4,5,null,null,6,7,null,8,null,9,10,null,null,11,null,12,null,13,null,null,14]
<strong>输出：</strong>[[1],[2,3,4,5],[6,7,8,9,10],[11,12,13],[14]]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>树的高度不会超过&nbsp;<code>1000</code></li>
    <li>树的节点总数在 <code>[0,&nbsp;10<sup>4</sup>]</code> 之间</li>
</ul>

## 解题思路

**DFS**

方法一依赖队列。若按深度递归，把节点值追加到 $\textit{ans}[i]$，层数不足时先扩一层，同样能得到层序。

少一个队列，递归栈承担层信息；同一层仍按孩子从左到右的访问顺序写入。

## 解题过程

我们可以使用深度优先搜索的方法，遍历整棵树。

我们定义一个辅助函数 $\textit{dfs}(\textit{root}, i)$，其中 $\textit{root}$ 表示当前节点，而 $i$ 表示当前层数。

在 $\textit{dfs}$ 函数中，我们首先判断 $\textit{root}$ 是否为空，若为空则直接返回。

否则，我们判断 $\textit{ans}$ 的长度是否小于等于 $i$，若是则说明当前层还没有加入到 $\textit{ans}$ 中，我们需要先加入一个空列表。然后将 $\textit{root}$ 的值加入 $\textit{ans}[i]$ 中。

接着，我们遍历 $\textit{root}$ 的所有子节点，对于每个子节点，我们调用 $\textit{dfs}(\textit{child}, i + 1)$。

在主函数中，我们调用 $\textit{dfs}(\textit{root}, 0)$，并返回 $\textit{ans}$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为 N 叉树的节点数。

## TypeScript 答案

```ts
/**
 * Definition for node.
 * class Node {
 *     val: number
 *     children: Node[]
 *     constructor(val?: number) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.children = []
 *     }
 * }
 */

function levelOrder(root: Node | null): number[][] {
    const ans: number[][] = [];
    const dfs = (root: Node | null, i: number) => {
        if (root === null) {
            return;
        }
        if (ans.length <= i) {
            ans.push([]);
        }
        const { val, children } = root;
        ans[i++].push(val);
        children.forEach(node => dfs(node, i));
    };
    dfs(root, 0);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0429.N-ary%20Tree%20Level%20Order%20Traversal/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
