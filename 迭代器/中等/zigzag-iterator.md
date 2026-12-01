# 281. 锯齿迭代器

迭代器 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/zigzag-iterator/)　|　[返回本类目录](../README.md)

## 题目

<p>给出两个整数向量&nbsp;<code>v1</code>&nbsp;和&nbsp;<code>v2</code>，请你实现一个迭代器，交替返回它们的元素。</p>

<p>实现&nbsp;<code>ZigzagIterator</code>&nbsp;类：</p>

<ul>
    <li><code>ZigzagIterator(List&lt;int&gt; v1, List&lt;int&gt; v2)</code>&nbsp;用两个向量&nbsp;<code>v1</code>&nbsp;和&nbsp;<code>v2</code>&nbsp;初始化对象。</li>
    <li><code>boolean hasNext()</code>&nbsp;如果迭代器还有元素返回&nbsp;<code>true</code>，否则返回 <code>false</code>。</li>
    <li><code>int next()</code>&nbsp;返回迭代器的当前元素并将迭代器移动到下一个元素。</li>
</ul>

<p><strong class="example">示例 1:</strong></p>

<pre>
<strong>输入：</strong>v1 = [1,2], v2 = [3,4,5,6]
<strong>输出：</strong>[1,3,2,4,5,6]
<strong>解释：</strong>通过重复调用 next 直到 hasNext 返回 false，那么 next 返回的元素的顺序应该是：[1,3,2,4,5,6]。
</pre>

<p><strong class="example">示例 2:</strong></p>

<pre>
<strong>输入：</strong>v1 = [1], v2 = []
<strong>输出：</strong>[1]
</pre>

<p><strong class="example">示例 3:</strong></p>

<pre>
<strong>输入：</strong>v1 = [], v2 = [1]
<strong>输出：</strong>[1]
</pre>

<p><strong>拓展：</strong>假如给你&nbsp;<code>k</code>&nbsp;个向量呢？你的代码在这种情况下的扩展性又会如何呢?</p>

<p><strong>拓展声明：</strong><br />
&nbsp;“锯齿” 顺序对于&nbsp;<code>k &gt; 2</code>&nbsp;的情况定义可能会有些歧义。所以，假如你觉得 “锯齿” 这个表述不妥，也可以认为这是一种&nbsp;“循环”。例如：</p>

<pre>
<strong>输入：</strong>v1 = [1,2,3], v2 = [4,5,6,7], v3 = [8,9]
<strong>输出：</strong>[1,4,8,2,5,9,3,6,7]
</pre>

## 解题思路

**交替迭代**

每个非空向量保留一个游标。把当前向量放到轮转队列尾部，即可轮流取数。

## 解题过程

初始登记两个非空向量。next 从队首游标读数，若该向量仍有元素就登记下一个游标。hasNext 检查是否还有待访问记录。

## TypeScript 答案

```ts
class ZigzagIterator {
    private items: [number[], number][] = [];
    private head = 0;
    constructor(v1: number[], v2: number[]) {
        for (const a of [v1, v2]) if (a.length) this.items.push([a, 0]);
    }
    next(): number {
        const [a, i] = this.items[this.head++];
        if (i + 1 < a.length) this.items.push([a, i + 1]);
        return a[i];
    }
    hasNext(): boolean {
        return this.head < this.items.length;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0200-0299/0281.Zigzag%20Iterator/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
