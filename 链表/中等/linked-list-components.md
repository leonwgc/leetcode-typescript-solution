# 817. 链表组件

链表 · 中等　|　[力扣原题](https://leetcode.cn/problems/linked-list-components/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个链表的头节点 <code>head</code>，该链表包含唯一的整数值，以及一个整数数组 <code>nums</code>，它是链表值的一个子集。</p>

<p>返回列表&nbsp;<code>nums</code>&nbsp;中组件的个数，这里对组件的定义为：链表中一段最长连续结点的值（该值必须在列表&nbsp;<code>nums</code>&nbsp;中）构成的集合。</p>

<p>&nbsp;</p>

<p><strong>示例&nbsp;1：</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0817.Linked%20List%20Components/images/lc-linkedlistcom1.jpg" /></p>

<pre>
<strong>输入:</strong> head = [0,1,2,3], nums = [0,1,3]
<strong>输出:</strong> 2
<strong>解释:</strong> 链表中,0 和 1 是相连接的，且 nums 中不包含 2，所以 [0, 1] 是 nums 的一个组件，同理 [3] 也是一个组件，故返回 2。</pre>

<p><strong>示例 2：</strong></p>

<p><strong>&nbsp;</strong><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0817.Linked%20List%20Components/images/lc-linkedlistcom2.jpg" /></p>

<pre>
<strong>输入:</strong> head = [0,1,2,3,4], nums = [0,3,1,4]
<strong>输出:</strong> 2
<strong>解释:</strong> 链表中，0 和 1 是相连接的，3 和 4 是相连接的，所以 [0, 1] 和 [3, 4] 是两个组件，故返回 2。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>链表中节点数为<code>n</code></li>
    <li><code>1 &lt;= n &lt;= 10<sup>4</sup></code></li>
    <li><code>0 &lt;= Node.val &lt; n</code></li>
    <li><code>Node.val</code>&nbsp;中所有值 <strong>不同</strong></li>
    <li><code>1 &lt;= nums.length &lt;= n</code></li>
    <li><code>0 &lt;= nums[i] &lt; n</code></li>
    <li><code>nums</code> 中所有值 <strong>不同</strong></li>
</ul>

## 解题思路

**哈希表 + 链表一次遍历**

连通分量是 $\textit{nums}$ 中值在链表上连续出现的极大段。 $n\le 10^4$，把 $\textit{nums}$ 放入集合后沿链表扫一遍即可，无需建图。

跳过不在集合中的结点；每遇到一段在集合中的连续结点计为一个分量，并滑过整段。分量个数即为答案。

## 解题过程

题目中需要判断链表中节点的值是否在数组 $\textit{nums}$ 中，因此我们可以使用哈希表 $s$ 存储数组 $\textit{nums}$ 中的值。

然后遍历链表，找到第一个在哈希表 $s$ 中的节点，然后从该节点开始遍历，直到遇到不在哈希表 $s$ 中的节点，这样就找到了一个组件，然后继续遍历链表，直到遍历完整个链表。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为链表的节点个数。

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

function numComponents(head: ListNode | null, nums: number[]): number {
    const set = new Set<number>(nums);
    let res = 0;
    let cur = head;
    let inSet = false;
    while (cur != null) {
        if (set.has(cur.val)) {
            if (!inSet) {
                inSet = true;
                res++;
            }
        } else {
            inSet = false;
        }
        cur = cur.next;
    }
    return res;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0817.Linked%20List%20Components/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
