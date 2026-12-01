# 382. 链表随机节点

水塘抽样 · 中等　|　[力扣原题](https://leetcode.cn/problems/linked-list-random-node/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个单链表，随机选择链表的一个节点，并返回相应的节点值。每个节点<strong> 被选中的概率一样</strong> 。</p>

<p>实现 <code>Solution</code> 类：</p>

<ul>
    <li><code>Solution(ListNode head)</code> 使用整数数组初始化对象。</li>
    <li><code>int getRandom()</code> 从链表中随机选择一个节点并返回该节点的值。链表中所有节点被选中的概率相等。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0300-0399/0382.Linked%20List%20Random%20Node/images/getrand-linked-list.jpg" style="width: 302px; height: 62px;" />
<pre>
<strong>输入</strong>
["Solution", "getRandom", "getRandom", "getRandom", "getRandom", "getRandom"]
[[[1, 2, 3]], [], [], [], [], []]
<strong>输出</strong>
[null, 1, 3, 2, 2, 3]

<strong>解释</strong>
Solution solution = new Solution([1, 2, 3]);
solution.getRandom(); // 返回 1
solution.getRandom(); // 返回 3
solution.getRandom(); // 返回 2
solution.getRandom(); // 返回 2
solution.getRandom(); // 返回 3
// getRandom() 方法应随机返回 1、2、3中的一个，每个元素被返回的概率相等。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li>链表中的节点数在范围 <code>[1, 10<sup>4</sup>]</code> 内</li>
    <li><code>-10<sup>4</sup> &lt;= Node.val &lt;= 10<sup>4</sup></code></li>
    <li>至多调用&nbsp;<code>getRandom</code> 方法 <code>10<sup>4</sup></code> 次</li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong></p>

<ul>
    <li>如果链表非常大且长度未知，该怎么处理？</li>
    <li>你能否在不使用额外空间的情况下解决此问题？</li>
</ul>

## 解题思路

**水塘抽样**

读到第 i 个节点时以 1/i 的概率替换答案。最后每个节点留下的概率相同。

## 解题过程

从头扫描，随访问数量增大而降低替换概率。此法只保存一个候选节点值，无需预先知道链表长度。

## TypeScript 答案

```ts
class Solution {
    constructor(private head: ListNode | null) {}
    getRandom(): number {
        let count = 0,
            answer = 0;
        for (let node = this.head; node; node = node.next) {
            if (Math.random() < 1 / ++count) answer = node.val;
        }
        return answer;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0382.Linked%20List%20Random%20Node/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
