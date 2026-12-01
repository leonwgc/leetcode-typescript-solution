# 3294. 将双链表转换为数组 II

双向链表 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/convert-doubly-linked-list-to-array-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个 <strong>双链表&nbsp;</strong>的&nbsp;<b>任意</b>&nbsp;<code>node</code>，其中的节点具有指向下一个节点的指针和上一个节点的指针。</p>

<p>返回一个 <strong>按顺序</strong> 包含链表中元素的整数数组。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong><span class="example-io">head = [1,2,3,4,5], node = 5</span></p>

<p><span class="example-io"><b>输出：</b>[1,2,3,4,5]</span></p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>head = [4,5,6,7,8], node = 8</span></p>

<p><span class="example-io"><b>输出：</b>[4,5,6,7,8]</span></p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>给定列表中的节点数在范围&nbsp;<code>[1, 500]</code>&nbsp;内。</li>
    <li><code>1 &lt;= Node.val &lt;= 1000</code></li>
    <li>所有节点的&nbsp;<code>Node.val</code>&nbsp;互不相同。</li>
</ul>

## 解题思路

**遍历链表**

给定的是双向链表中任意一个节点，需要输出整表从左到右的值。先向左走到头，再向右收集。

沿 `prev` 直到空，然后与 I 相同沿 `next` 写入数组。节点至多 $500$，两次线性遍历。

## 解题过程

我们可以从给定的节点开始，往前遍历链表，直到遍历到头节点，然后再从头节点开始往后遍历链表，将遍历到的节点的值添加到答案数组中。

遍历结束后，返回答案数组即可。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为链表的节点个数。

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

function toArray(node: _Node | null): number[] {
    while (node && node.prev) {
        node = node.prev;
    }
    const ans: number[] = [];
    for (; node; node = node.next) {
        ans.push(node.val);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3200-3299/3294.Convert%20Doubly%20Linked%20List%20to%20Array%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
