# 381. O(1) 时间插入、删除和获取随机元素 - 允许重复

随机化 · 困难　|　[力扣原题](https://leetcode.cn/problems/insert-delete-getrandom-o1-duplicates-allowed/)　|　[返回本类目录](../README.md)

## 题目

<p><code>RandomizedCollection</code> 是一种包含数字集合(可能是重复的)的数据结构。它应该支持插入和删除特定元素，以及删除随机元素。</p>

<p>实现 <code>RandomizedCollection</code> 类:</p>

<ul>
    <li><code>RandomizedCollection()</code>初始化空的 <code>RandomizedCollection</code> 对象。</li>
    <li><code>bool insert(int val)</code>&nbsp;将一个 <code>val</code> 项插入到集合中，即使该项已经存在。如果该项不存在，则返回 <code>true</code> ，否则返回 <code>false</code> 。</li>
    <li><code>bool remove(int val)</code>&nbsp;如果存在，从集合中移除一个 <code>val</code> 项。如果该项存在，则返回 <code>true</code> ，否则返回 <code>false</code> 。注意，如果 <code>val</code> 在集合中出现多次，我们只删除其中一个。</li>
    <li><code>int getRandom()</code> 从当前的多个元素集合中返回一个随机元素。每个元素被返回的概率与集合中包含的相同值的数量 <strong>线性相关</strong> 。</li>
</ul>

<p>您必须实现类的函数，使每个函数的 <strong>平均</strong> 时间复杂度为 <code>O(1)</code> 。</p>

<p><strong>注意：</strong>生成测试用例时，只有在 <code>RandomizedCollection</code> 中 <strong>至少有一项</strong> 时，才会调用 <code>getRandom</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<pre>
<strong>输入</strong>
["RandomizedCollection", "insert", "insert", "insert", "getRandom", "remove", "getRandom"]
[[], [1], [1], [2], [], [1], []]
<strong>输出</strong>
[null, true, false, true, 2, true, 1]

<strong>解释</strong>
RandomizedCollection collection = new RandomizedCollection();// 初始化一个空的集合。
collection.insert(1);   // 返回 true，因为集合不包含 1。
                        // 将 1 插入到集合中。
collection.insert(1);   // 返回 false，因为集合包含 1。
&nbsp;                       // 将另一个 1 插入到集合中。集合现在包含 [1,1]。
collection.insert(2);   // 返回 true，因为集合不包含 2。
&nbsp;                       // 将 2 插入到集合中。集合现在包含 [1,1,2]。
collection.getRandom(); // getRandom 应当:
&nbsp;                       // 有 2/3 的概率返回 1,
&nbsp;                       // 1/3 的概率返回 2。
collection.remove(1);   // 返回 true，因为集合包含 1。
&nbsp;                       // 从集合中移除 1。集合现在包含 [1,2]。
collection.getRandom(); // getRandom 应该返回 1 或 2，两者的可能性相同。</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>-2<sup>31</sup>&nbsp;&lt;= val &lt;= 2<sup>31</sup>&nbsp;- 1</code></li>
    <li><code>insert</code>,&nbsp;<code>remove</code>&nbsp;和&nbsp;<code>getRandom</code>&nbsp;最多 <strong>总共</strong> 被调用&nbsp;<code>2 * 10<sup>5</sup></code>&nbsp;次</li>
    <li>当调用 <code>getRandom</code> 时，数据结构中 <strong>至少有一个</strong> 元素</li>
</ul>

## 解题思路

**数组和下标集合**

数组中每次出现都占一个独立位置，等概率抽下标即可按出现次数采样。集合保存每个值的所有位置。

## 解题过程

删除时把尾元素移到被删位置，并同步更新两个集合。即使尾部与被删值相同，也先删除旧映射再写入新位置。

## TypeScript 答案

```ts
class RandomizedCollection {
    private values: number[] = [];
    private positions = new Map<number, Set<number>>();
    insert(val: number): boolean {
        let indices = this.positions.get(val);
        if (!indices) {
            indices = new Set();
            this.positions.set(val, indices);
        }
        const first = indices.size === 0;
        indices.add(this.values.length);
        this.values.push(val);
        return first;
    }
    remove(val: number): boolean {
        const indices = this.positions.get(val);
        if (!indices?.size) return false;
        const i = indices.values().next().value!,
            end = this.values.length - 1,
            last = this.values[end];
        indices.delete(i);
        if (i !== end) {
            this.values[i] = last;
            const moved = this.positions.get(last)!;
            moved.delete(end);
            moved.add(i);
        }
        this.values.pop();
        if (!indices.size) this.positions.delete(val);
        return true;
    }
    getRandom(): number {
        return this.values[Math.floor(Math.random() * this.values.length)];
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0381.Insert%20Delete%20GetRandom%20O%281%29%20-%20Duplicates%20allowed/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
