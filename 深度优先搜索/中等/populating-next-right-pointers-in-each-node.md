# 116. 填充每个节点的下一个右侧节点指针

深度优先搜索 · 中等　|　[力扣原题](https://leetcode.cn/problems/populating-next-right-pointers-in-each-node/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个&nbsp;<strong>完美二叉树&nbsp;</strong>，其所有叶子节点都在同一层，每个父节点都有两个子节点。二叉树定义如下：</p>

<pre>
struct Node {
  int val;
  Node *left;
  Node *right;
  Node *next;
}</pre>

<p>填充它的每个 next 指针，让这个指针指向其下一个右侧节点。如果找不到下一个右侧节点，则将 next 指针设置为 <code>NULL</code>。</p>

<p>初始状态下，所有&nbsp;next 指针都被设置为 <code>NULL</code>。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0100-0199/0116.Populating%20Next%20Right%20Pointers%20in%20Each%20Node/images/116_sample.png" style="height: 171px; width: 500px;" /></p>

<pre>
<b>输入：</b>root = [1,2,3,4,5,6,7]
<b>输出：</b>[1,#,2,3,#,4,5,6,7,#]
<b>解释：</b>给定二叉树如图 A 所示，你的函数应该填充它的每个 next 指针，以指向其下一个右侧节点，如图 B 所示。序列化的输出按层序遍历排列，同一层节点由 next 指针连接，'#' 标志着每一层的结束。
</pre>

<p><meta charset="UTF-8" /></p>

<p><strong>示例 2:</strong></p>

<pre>
<b>输入：</b>root = []
<b>输出：</b>[]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>树中节点的数量在<meta charset="UTF-8" />&nbsp;<code>[0, 2<sup>12</sup>&nbsp;- 1]</code>&nbsp;范围内</li>
    <li><code>-1000 &lt;= node.val &lt;= 1000</code></li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong></p>

<ul>
    <li>你只能使用常量级额外空间。</li>
    <li>使用递归解题也符合要求，本题中递归程序占用的栈空间不算做额外的空间复杂度。</li>
</ul>

## 解题思路

**DFS**

方法一要用队列保存整层。完美二叉树中，一个节点的左右孩子相邻，右孩子的下一个是兄弟的左孩子。父层的 $\textit{next}$ 已经连好，可以当作遍历下一层的线索，递归把相邻指针接上，不再需要队列。

## 解题过程

使用递归进行前序遍历，每次遍历到一个节点时，将其左右子节点按顺序连接起来。

具体地，我们设计一个函数 $\textit{dfs}(\textit{left}, \textit{right})$，表示将 $\textit{left}$ 节点的 $\textit{next}$ 指针指向 $\textit{right}$ 节点。在函数中，我们首先判断 $\textit{left}$ 和 $\textit{right}$ 是否为空，若都不为空，则将 $\textit{left}.\textit{next}$ 指向 $\textit{right}$，然后递归地调用 $\textit{dfs}(\textit{left}.\textit{left}, \textit{left}.\textit{right})$, $\textit{dfs}(\textit{left}.\textit{right}, \textit{right}.\textit{left})$, $\textit{dfs}(\textit{right}.\textit{left}, \textit{right}.\textit{right})$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为二叉树的节点个数。

## TypeScript 答案

```ts
/**
 * Definition for Node.
 * class Node {
 *     val: number
 *     left: Node | null
 *     right: Node | null
 *     next: Node | null
 *     constructor(val?: number, left?: Node, right?: Node, next?: Node) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.left = (left===undefined ? null : left)
 *         this.right = (right===undefined ? null : right)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function connect(root: Node | null): Node | null {
    if (root == null) {
        return root;
    }
    const queue = [root];
    while (queue.length !== 0) {
        const n = queue.length;
        let pre = null;
        for (let i = 0; i < n; i++) {
            const node = queue.shift();
            node.next = pre;
            pre = node;
            const { left, right } = node;
            left && queue.push(right, left);
        }
    }
    return root;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0116.Populating%20Next%20Right%20Pointers%20in%20Each%20Node/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
