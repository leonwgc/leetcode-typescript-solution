# 2487. 从链表中移除节点

链表 · 中等　|　[力扣原题](https://leetcode.cn/problems/remove-nodes-from-linked-list/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个链表的头节点 <code>head</code> 。</p>

<p>移除每个右侧有一个更大数值的节点。</p>

<p>返回修改后链表的头节点<em> </em><code>head</code><em> </em>。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/2400-2499/2487.Remove%20Nodes%20From%20Linked%20List/images/drawio.png" style="width: 631px; height: 51px;" /></p>

<pre>
<strong>输入：</strong>head = [5,2,13,3,8]
<strong>输出：</strong>[13,8]
<strong>解释：</strong>需要移除的节点是 5 ，2 和 3 。
- 节点 13 在节点 5 右侧。
- 节点 13 在节点 2 右侧。
- 节点 8 在节点 3 右侧。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>head = [1,1,1,1]
<strong>输出：</strong>[1,1,1,1]
<strong>解释：</strong>每个节点的值都是 1 ，所以没有需要移除的节点。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>给定列表中的节点数目在范围 <code>[1, 10<sup>5</sup>]</code> 内</li>
    <li><code>1 &lt;= Node.val &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**单调栈（链表原地）**

方法一额外用了值数组与新节点。改为在原链表上维护节点栈：当前值更大则弹栈，再把新的栈顶 $\textit{next}$ 接到当前节点。虚拟头初值为 $+\infty$，避免空栈。

## 解题过程

不使用数组，直接遍历链表，维护从栈底到栈顶单调递减的节点栈。当前值更大时弹出栈顶；若栈非空，把栈顶的 $\textit{next}$ 指向当前节点，否则接到虚拟头节点后面。然后将当前节点入栈。遍历结束后返回虚拟头节点的 $\textit{next}$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是链表的长度。

## TypeScript 答案

```ts
/**
 * Definition for singly-linked list.
 * class ListNode {
 *     val: number
 *     next: ListNode | null
 *     constructor(val?: number, next?: ListNode | null) {
 *         this.val = (val===undefined ? 0 : val)
 *         this.next = (next===undefined ? null : next)
 *     }
 * }
 */

function removeNodes(head: ListNode | null): ListNode | null {
    const dummy = new ListNode(Infinity, head);
    const stk: ListNode[] = [dummy];
    for (let cur = head; cur; cur = cur.next) {
        while (stk.at(-1)!.val < cur.val) {
            stk.pop();
        }
        stk.at(-1)!.next = cur;
        stk.push(cur);
    }
    return dummy.next;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2400-2499/2487.Remove%20Nodes%20From%20Linked%20List/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
