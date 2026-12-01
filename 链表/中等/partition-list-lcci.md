# 面试题 02.04. 分割链表

链表 · 中等　|　[力扣原题](https://leetcode.cn/problems/partition-list-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个链表的头节点 <code>head</code> 和一个特定值<em> </em><code>x</code> ，请你对链表进行分隔，使得所有 <strong>小于</strong> <code>x</code> 的节点都出现在 <strong>大于或等于</strong> <code>x</code> 的节点之前。</p>

<p>你不需要&nbsp;<strong>保留</strong>&nbsp;每个分区中各节点的初始相对位置。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/lcci/02.04.Partition%20List/images/partition.jpg" style="width: 662px; height: 222px;" />

<pre>
<strong>输入：</strong>head = [1,4,3,2,5,2], x = 3
<strong>输出</strong>：[1,2,2,4,3,5]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>head = [2,1], x = 2
<strong>输出</strong>：[1,2]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>链表中节点的数目在范围 <code>[0, 200]</code> 内</li>
    <li><code>-100 &lt;= Node.val &lt;= 100</code></li>
    <li><code>-200 &lt;= x &lt;= 200</code></li>
</ul>

## 解题思路

**拼接链表**

要把小于 $x$ 的节点稳定地排在其余节点之前。若先收集再重建，需要额外节点或数组；就地交换值则难以保持相对次序。

相对次序只要求「小的一段」与「不小于的一段」各自保持原先后，因此可拆成两条链再拼接。

用 $\textit{left}$、 $\textit{right}$ 两条带虚拟头的链分别尾插，遍历结束后令 $\textit{p1}.\textit{next} = \textit{right}.\textit{next}$ 并断开 $\textit{p2}.\textit{next}$，返回 $\textit{left}.\textit{next}$。节点只改指针，空间 $O(1)$。

## 解题过程

我们创建两个链表 $\textit{left}$ 和 $\textit{right}$，分别用于存储小于 $x$ 的节点和大于等于 $x$ 的节点。

然后我们用两个指针 $\textit{p1}$ 和 $\textit{p2}$ 分别指向 $\textit{left}$ 和 $\textit{right}$ 的最后一个节点，初始时 $\textit{p1}$ 和 $\textit{p2}$ 都指向一个虚拟头节点。

接下来我们遍历链表 $\textit{head}$，如果当前节点的值小于 $x$，我们就将当前节点添加到 $\textit{left}$ 链表的末尾，即 $\textit{p1}.\textit{next} = \textit{head}$，然后令 $\textit{p1} = \textit{p1}.\textit{next}$；否则我们就将当前节点添加到 $\textit{right}$ 链表的末尾，即 $\textit{p2}.\textit{next} = \textit{head}$，然后令 $\textit{p2} = \textit{p2}.\textit{next}$。

遍历结束后，我们将 $\textit{left}$ 链表的尾节点指向 $\textit{right}$ 链表的第一个有效节点，即 $\textit{p1}.\textit{next} = \textit{right}.\textit{next}$，然后将 $\textit{right}$ 链表的尾节点指向空节点，即 $\textit{p2}.\textit{next} = \textit{null}$。

最后我们返回 $\textit{left}$ 链表的第一个有效节点。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 是链表的长度。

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

function partition(head: ListNode | null, x: number): ListNode | null {
    const [left, right] = [new ListNode(), new ListNode()];
    let [p1, p2] = [left, right];
    for (; head; head = head.next) {
        if (head.val < x) {
            p1.next = head;
            p1 = p1.next;
        } else {
            p2.next = head;
            p2 = p2.next;
        }
    }
    p1.next = right.next;
    p2.next = null;
    return left.next;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/02.04.Partition%20List/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
