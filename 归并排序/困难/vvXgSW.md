# LCR 078. 合并 K 个升序链表

归并排序 · 困难　|　[力扣原题](https://leetcode.cn/problems/vvXgSW/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个链表数组，每个链表都已经按升序排列。</p>

<p>请将所有链表合并到一个升序链表中，返回合并后的链表。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>lists = [[1,4,5],[1,3,4],[2,6]]
<strong>输出：</strong>[1,1,2,3,4,4,5,6]
<strong>解释：</strong>链表数组如下：
[
  1-&gt;4-&gt;5,
  1-&gt;3-&gt;4,
  2-&gt;6
]
将它们合并到一个有序链表中得到。
1-&gt;1-&gt;2-&gt;3-&gt;4-&gt;4-&gt;5-&gt;6
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>lists = []
<strong>输出：</strong>[]
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>lists = [[]]
<strong>输出：</strong>[]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>k == lists.length</code></li>
    <li><code>0 &lt;= k &lt;= 10^4</code></li>
    <li><code>0 &lt;= lists[i].length &lt;= 500</code></li>
    <li><code>-10^4 &lt;= lists[i][j] &lt;= 10^4</code></li>
    <li><code>lists[i]</code> 按 <strong>升序</strong> 排列</li>
    <li><code>lists[i].length</code> 的总和不超过 <code>10^4</code></li>
</ul>

<p>&nbsp;</p>

<p><meta charset="UTF-8" />注意：本题与主站 23&nbsp;题相同：&nbsp;<a href="https://leetcode.cn/problems/merge-k-sorted-lists/">https://leetcode.cn/problems/merge-k-sorted-lists/</a></p>

## 解题思路

**分治合并链表**

两条有序链表可以线性归并。每轮将链表两两合并，使每个节点最多参与对数轮合并。

## 解题过程

用哨兵和尾指针依次取较小头节点，然后连接未耗尽的部分。步长从 1 开始倍增，最终第一个位置即为合并链表。

## TypeScript 答案

```ts
function mergeKLists(lists: (ListNode | null)[]): ListNode | null {
    function merge(a: ListNode | null, b: ListNode | null): ListNode | null {
        const dummy = new ListNode();
        let tail = dummy;
        while (a && b) {
            if (a.val <= b.val) {
                tail.next = a;
                a = a.next;
            } else {
                tail.next = b;
                b = b.next;
            }
            tail = tail.next;
        }
        tail.next = a ?? b;
        return dummy.next;
    }
    for (let step = 1; step < lists.length; step *= 2)
        for (let i = 0; i + step < lists.length; i += 2 * step)
            lists[i] = merge(lists[i], lists[i + step]);
    return lists[0] ?? null;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof2/%E5%89%91%E6%8C%87%20Offer%20II%20078.%20%E5%90%88%E5%B9%B6%E6%8E%92%E5%BA%8F%E9%93%BE%E8%A1%A8/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
