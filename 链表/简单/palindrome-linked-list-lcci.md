# 面试题 02.06. 回文链表

链表 · 简单　|　[力扣原题](https://leetcode.cn/problems/palindrome-linked-list-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>编写一个函数，检查输入的链表是否是回文的。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入： </strong>1-&gt;2
<strong>输出：</strong> false
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入： </strong>1-&gt;2-&gt;2-&gt;1
<strong>输出：</strong> true
</pre>

<p>&nbsp;</p>

<p><strong>进阶：</strong><br>
你能否用 O(n) 时间复杂度和 O(1) 空间复杂度解决此题？</p>

## 解题思路

**快慢指针 + 反转链表**

判断链表是否回文，可将值拷入数组再双指针比较，空间 $O(n)$。题目允许改写链表时，希望额外空间为常数。

回文比较的是前半与反转后的后半。快慢指针先定位中点，再原地反转后半段，最后同步比较。

偶数长度时慢指针停在左中点，从其 `next` 起反转；比较时只走后半长度。断开 `slow.next` 以免与反转链交织。

## 解题过程

我们首先判断链表是否为空，如果为空，直接返回 `true`。

接下来，我们使用快慢指针找到链表的中点，如果链表长度为奇数，那么慢指针指向的就是中点，如果链表长度为偶数，那么慢指针指向的是中间两个节点的前一个节点。

然后，我们将慢指针之后的链表反转，这样我们就得到了链表的后半部分，其中链表头节点为 $p$。

最后，我们循环比较链表的前半部分和后半部分，如果有不相等的节点，直接返回 `false`，否则遍历完链表后返回 `true`。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为链表的长度。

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

function isPalindrome(head: ListNode | null): boolean {
    if (!head) {
        return true;
    }
    let slow = head;
    let fast = head.next;
    while (fast && fast.next) {
        slow = slow.next;
        fast = fast.next.next;
    }
    let p = slow.next;
    slow.next = null;
    const dummy = new ListNode(0);
    while (p) {
        const next = p.next;
        p.next = dummy.next;
        dummy.next = p;
        p = next;
    }
    p = dummy.next;
    while (p) {
        if (head.val !== p.val) {
            return false;
        }
        head = head.next;
        p = p.next;
    }
    return true;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/02.06.Palindrome%20Linked%20List/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
