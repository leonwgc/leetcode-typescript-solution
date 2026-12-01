# 3263. 将双链表转换为数组 I

双向链表 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/convert-doubly-linked-list-to-array-i/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个 <strong>双链表&nbsp;</strong>的&nbsp;<code>head</code>&nbsp;节点，其中的节点具有指向下一个节点的指针和上一个节点的指针。</p>

<p>返回一个 <strong>按顺序</strong> 包含链表中元素的整数数组。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>head = [1,2,3,4,3,2,1]</span></p>

<p><span class="example-io"><b>输出：</b>[1,2,3,4,3,2,1]</span></p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>head = [2,2,2,2,2]</span></p>

<p><span class="example-io"><b>输出：</b>[2,2,2,2,2]</span></p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>head = [3,2,3,2,3,2]</span></p>

<p><span class="example-io"><b>输出：</b>[3,2,3,2,3,2]</span></p>
</div>

<p>&nbsp;</p>

<p><b>提示：</b></p>

<ul>
    <li>给定链表中节点的数量在&nbsp;<code>[1, 50]</code>&nbsp;范围。</li>
    <li><code>1 &lt;= Node.val &lt;= 50</code></li>
</ul>

## 解题思路

**直接遍历**

给定双向链表的头节点，输出从左到右的值。节点数有限，按 `next` 走一遍即可，无需利用 `prev`。

循环取出 $\textit{root}.\textit{val}$ 再前进，直到空。线性时间，额外空间除答案外为常数。

## 解题过程

我们可以直接遍历链表，将节点的值依次添加到答案数组 $\textit{ans}$ 中。

遍历结束后，返回答案数组 $\textit{ans}$ 即可。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为链表的长度。

## TypeScript 答案

```ts
/**
 * Definition for _Node.
 * class _Node {
 *     val: number
 *     prev: _Node | null
 *     next: _Node | null
 *
 *     constructor(val?: number, prev? : _Node, next? : _Node) {
 *         this.val = (val===undefined ? 0 : val);
 *         this.prev = (prev===undefined ? null : prev);
 *         this.next = (next===undefined ? null : next);
 *     }
 * }
 */

function toArray(head: _Node | null): number[] {
    const ans: number[] = [];
    for (; head; head = head.next) {
        ans.push(head.val);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3200-3299/3263.Convert%20Doubly%20Linked%20List%20to%20Array%20I/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
