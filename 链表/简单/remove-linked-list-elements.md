# 203. 移除链表元素

链表 · 简单　|　[力扣原题](https://leetcode.cn/problems/remove-linked-list-elements/)　|　[返回本类目录](../README.md)

## 题目

给你一个链表的头节点 <code>head</code> 和一个整数 <code>val</code> ，请你删除链表中所有满足 <code>Node.val == val</code> 的节点，并返回 <strong>新的头节点</strong> 。
<p> </p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0200-0299/0203.Remove%20Linked%20List%20Elements/images/removelinked-list.jpg" style="width: 500px; height: 142px;" />
<pre>
<strong>输入：</strong>head = [1,2,6,3,4,5,6], val = 6
<strong>输出：</strong>[1,2,3,4,5]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>head = [], val = 1
<strong>输出：</strong>[]
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>head = [7,7,7,7], val = 7
<strong>输出：</strong>[]
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li>列表中的节点数目在范围 <code>[0, 10<sup>4</sup>]</code> 内</li>
    <li><code>1 <= Node.val <= 50</code></li>
    <li><code>0 <= val <= 50</code></li>
</ul>

## 解题思路

删除值为 $\textit{val}$ 的结点只需改前驱指针，但头结点本身可能被删，直接维护 $\textit{head}$ 要分多种情况。

## 解题过程

为此在链表前加哑结点，用 $\textit{pre}$ 观察后继：若后继值等于 $\textit{val}$ 则跳过该结点，否则前进。最后返回 $\textit{dummy}.\textit{next}$。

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

function removeElements(head: ListNode | null, val: number): ListNode | null {
    const dummy: ListNode = new ListNode(0, head);
    let cur: ListNode = dummy;
    while (cur.next != null) {
        if (cur.next.val === val) {
            cur.next = cur.next.next;
        } else {
            cur = cur.next;
        }
    }
    return dummy.next;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0200-0299/0203.Remove%20Linked%20List%20Elements/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
