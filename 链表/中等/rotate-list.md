# 61. 旋转链表

链表 · 中等　|　[力扣原题](https://leetcode.cn/problems/rotate-list/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个链表的头节点 <code>head</code> ，旋转链表，将链表每个节点向右移动&nbsp;<code>k</code><em>&nbsp;</em>个位置。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0000-0099/0061.Rotate%20List/images/rotate1.jpg" style="width: 450px;" />
<pre>
<strong>输入：</strong>head = [1,2,3,4,5], k = 2
<strong>输出：</strong>[4,5,1,2,3]
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0000-0099/0061.Rotate%20List/images/roate2.jpg" style="width: 305px; height: 350px;" />
<pre>
<strong>输入：</strong>head = [0,1,2], k = 4
<strong>输出：</strong>[2,0,1]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>链表中节点的数目在范围 <code>[0, 500]</code> 内</li>
    <li><code>-100 &lt;= Node.val &lt;= 100</code></li>
    <li><code>0 &lt;= k &lt;= 2 * 10<sup>9</sup></code></li>
</ul>

## 解题思路

**快慢指针 + 链表拼接**

链表没有随机下标，若拷入数组再右移重建，节点数 $n \le 500$，额外空间可以接受。然而 $k$ 最大可达 $2 \times 10^9$，不能按次旋转。

注意到向右旋转 $k$ 次与旋转 $k \bmod n$ 次等价，新的头节点即为倒数第 $k$ 个节点。因此需要先求出 $n$，再定位断开位置。为此可以让快指针先走出有效的 $k$ 步，再与慢指针同步前进，直至快指针到达尾节点，此时慢指针恰停在新头的前驱。随后只需改动若干指针即可完成拼接，额外空间为 $O(1)$。

## 解题过程

我们先判断链表节点数是否小于 $2$，如果是，直接返回 $\textit{head}$ 即可。

否则，我们先统计链表节点数 $n$，然后将 $k$ 对 $n$ 取模，得到 $k$ 的有效值。

如果 $k$ 的有效值为 $0$，说明链表不需要旋转，直接返回 $\textit{head}$ 即可。

否则，我们用快慢指针，让快指针先走 $k$ 步，然后快慢指针同时走，直到快指针走到链表尾部，此时慢指针的下一个节点就是新的链表头节点。

最后，我们将链表拼接起来即可。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 是链表节点数。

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

function rotateRight(head: ListNode | null, k: number): ListNode | null {
    if (!head || !head.next) {
        return head;
    }
    let cur = head;
    let n = 0;
    while (cur) {
        cur = cur.next;
        ++n;
    }
    k %= n;
    if (k === 0) {
        return head;
    }
    let fast = head;
    let slow = head;
    while (k--) {
        fast = fast.next;
    }
    while (fast.next) {
        fast = fast.next;
        slow = slow.next;
    }
    const ans = slow.next;
    slow.next = null;
    fast.next = head;
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0061.Rotate%20List/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
