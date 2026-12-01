# LCR 155. 将二叉搜索树转化为排序的双向链表

双向链表 · 中等　|　[力扣原题](https://leetcode.cn/problems/er-cha-sou-suo-shu-yu-shuang-xiang-lian-biao-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>将一个 <strong>二叉搜索树</strong> 就地转化为一个 <strong>已排序的双向循环链表</strong> 。</p>

<p>对于双向循环列表，你可以将左右孩子指针作为双向循环链表的前驱和后继指针，第一个节点的前驱是最后一个节点，最后一个节点的后继是第一个节点。</p>

<p>特别地，我们希望可以 <strong>就地</strong> 完成转换操作。当转化完成以后，树中节点的左指针需要指向前驱，树中节点的右指针需要指向后继。还需要返回链表中最小元素的指针。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>root = [4,2,5,1,3]

<img src="https://assets.leetcode.com/uploads/2018/10/12/bstdllreturndll.png" />
<strong>输出：</strong>[1,2,3,4,5]

<strong>解释：</strong>下图显示了转化后的二叉搜索树，实线表示后继关系，虚线表示前驱关系。
<img src="https://assets.leetcode.com/uploads/2018/10/12/bstdllreturnbst.png" />
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>root = [2,1,3]
<strong>输出：</strong>[1,2,3]
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>root = []
<strong>输出：</strong>[]
<strong>解释：</strong>输入是空树，所以输出也是空链表。
</pre>

<p><strong>示例 4：</strong></p>

<pre>
<strong>输入：</strong>root = [1]
<strong>输出：</strong>[1]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>-1000 &lt;= Node.val &lt;= 1000</code></li>
    <li><code>Node.left.val &lt; Node.val &lt; Node.right.val</code></li>
    <li><code>Node.val</code> 的所有值都是独一无二的</li>
    <li><code>0 &lt;= Number of Nodes &lt;= 2000</code></li>
</ul>

<p>注意：本题与主站 426 题相同：<a href="https://leetcode.cn/problems/convert-binary-search-tree-to-sorted-doubly-linked-list/" rel="noopener noreferrer" target="_blank">https://leetcode.cn/problems/convert-binary-search-tree-to-sorted-doubly-linked-list/</a></p>

## 解题思路

**中序遍历与双向链表**

二叉搜索树的中序序列按值递增。在访问每个节点时就可以连接它与上一个节点。

## 解题过程

用栈迭代中序遍历，记录首节点与前驱。遍历结束后再把首尾互连，空树直接返回空。

## TypeScript 答案

```ts
function treeToDoublyList(root: Node | null): Node | null {
    if (!root) return null;
    const stack: Node[] = [];
    let cur: Node | null = root,
        first: Node | null = null,
        prev: Node | null = null;
    while (cur || stack.length) {
        while (cur) {
            stack.push(cur);
            cur = cur.left;
        }
        cur = stack.pop()!;
        if (prev) {
            prev.right = cur;
            cur.left = prev;
        } else first = cur;
        prev = cur;
        cur = cur.right;
    }
    first!.left = prev;
    prev!.right = first;
    return first;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9836.%20%E4%BA%8C%E5%8F%89%E6%90%9C%E7%B4%A2%E6%A0%91%E4%B8%8E%E5%8F%8C%E5%90%91%E9%93%BE%E8%A1%A8/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
