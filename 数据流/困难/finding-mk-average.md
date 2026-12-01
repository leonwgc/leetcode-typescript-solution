# 1825. 求出 MK 平均值

数据流 · 困难　|　[力扣原题](https://leetcode.cn/problems/finding-mk-average/)　|　[返回本类目录](../README.md)

## 题目

<p>给你两个整数&nbsp;<code>m</code>&nbsp;和&nbsp;<code>k</code>&nbsp;，以及数据流形式的若干整数。你需要实现一个数据结构，计算这个数据流的 <b>MK 平均值</b>&nbsp;。</p>

<p><strong>MK 平均值</strong>&nbsp;按照如下步骤计算：</p>

<ol>
    <li>如果数据流中的整数少于 <code>m</code>&nbsp;个，<strong>MK 平均值</strong>&nbsp;为 <code>-1</code>&nbsp;，否则将数据流中最后 <code>m</code>&nbsp;个元素拷贝到一个独立的容器中。</li>
    <li>从这个容器中删除最小的 <code>k</code>&nbsp;个数和最大的 <code>k</code>&nbsp;个数。</li>
    <li>计算剩余元素的平均值，并 <strong>向下取整到最近的整数</strong>&nbsp;。</li>
</ol>

<p>请你实现&nbsp;<code>MKAverage</code>&nbsp;类：</p>

<ul>
    <li><code>MKAverage(int m, int k)</code>&nbsp;用一个空的数据流和两个整数 <code>m</code>&nbsp;和 <code>k</code>&nbsp;初始化&nbsp;<strong>MKAverage</strong>&nbsp;对象。</li>
    <li><code>void addElement(int num)</code>&nbsp;往数据流中插入一个新的元素&nbsp;<code>num</code>&nbsp;。</li>
    <li><code>int calculateMKAverage()</code>&nbsp;对当前的数据流计算并返回 <strong>MK 平均数</strong>&nbsp;，结果需 <strong>向下取整到最近的整数</strong> 。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>
["MKAverage", "addElement", "addElement", "calculateMKAverage", "addElement", "calculateMKAverage", "addElement", "addElement", "addElement", "calculateMKAverage"]
[[3, 1], [3], [1], [], [10], [], [5], [5], [5], []]
<strong>输出：</strong>
[null, null, null, -1, null, 3, null, null, null, 5]

<strong>解释：</strong>
MKAverage obj = new MKAverage(3, 1);
obj.addElement(3);        // 当前元素为 [3]
obj.addElement(1);        // 当前元素为 [3,1]
obj.calculateMKAverage(); // 返回 -1 ，因为 m = 3 ，但数据流中只有 2 个元素
obj.addElement(10);       // 当前元素为 [3,1,10]
obj.calculateMKAverage(); // 最后 3 个元素为 [3,1,10]
                          // 删除最小以及最大的 1 个元素后，容器为 [3]
                          // [3] 的平均值等于 3/1 = 3 ，故返回 3
obj.addElement(5);        // 当前元素为 [3,1,10,5]
obj.addElement(5);        // 当前元素为 [3,1,10,5,5]
obj.addElement(5);        // 当前元素为 [3,1,10,5,5,5]
obj.calculateMKAverage(); // 最后 3 个元素为 [5,5,5]
                          // 删除最小以及最大的 1 个元素后，容器为 [5]
                          // [5] 的平均值等于 5/1 = 5 ，故返回 5
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>3 &lt;= m &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= k*2 &lt; m</code></li>
    <li><code>1 &lt;= num &lt;= 10<sup>5</sup></code></li>
    <li><code>addElement</code> 与&nbsp;<code>calculateMKAverage</code>&nbsp;总操作次数不超过 <code>10<sup>5</sup></code> 次。</li>
</ul>

## 解题思路

**滑动窗口与顺序统计树**

保留最近 m 项并按值排序。去掉最小 k 项和最大 k 项后，剩余元素和等于两个排名前缀和的差。

## 解题过程

环形数组定位移出的元素，带子树计数与总和的随机平衡树负责插删和排名前缀求和。窗口未满返回 -1，装满后对中间平均值向下取整。

## TypeScript 答案

```ts
class MKAverage {
    private ordered = new OrderedNumbers();
    private slot = 0;
    private ring: number[] = [];
    constructor(
        private m: number,
        private k: number,
    ) {}
    addElement(num: number): void {
        if (this.ring.length === this.m) this.ordered.remove(this.ring[this.slot]);
        this.ring[this.slot] = num;
        this.slot = (this.slot + 1) % this.m;
        this.ordered.add(num);
    }
    calculateMKAverage(): number {
        return this.ring.length < this.m
            ? -1
            : Math.floor(
                  (this.ordered.prefix(this.m - this.k) - this.ordered.prefix(this.k)) /
                      (this.m - 2 * this.k),
              );
    }
}
class RankNode {
    left: RankNode | null = null;
    right: RankNode | null = null;
    priority = Math.random();
    count = 1;
    size = 1;
    sum: number;
    constructor(public value: number) {
        this.sum = value;
    }
}
class OrderedNumbers {
    private root: RankNode | null = null;
    private refresh(t: RankNode): RankNode {
        t.size = t.count + (t.left?.size ?? 0) + (t.right?.size ?? 0);
        t.sum = t.value * t.count + (t.left?.sum ?? 0) + (t.right?.sum ?? 0);
        return t;
    }
    private join(a: RankNode | null, b: RankNode | null): RankNode | null {
        if (!a || !b) return a ?? b;
        if (a.priority > b.priority) {
            a.right = this.join(a.right, b);
            return this.refresh(a);
        }
        b.left = this.join(a, b.left);
        return this.refresh(b);
    }
    private update(t: RankNode | null, v: number, delta: number): RankNode | null {
        if (!t) return new RankNode(v);
        if (v === t.value) {
            t.count += delta;
            if (!t.count) return this.join(t.left, t.right);
        } else if (v < t.value) {
            t.left = this.update(t.left, v, delta);
            if (t.left && t.left.priority > t.priority) {
                const high = t.left;
                t.left = high.right;
                high.right = this.refresh(t);
                return this.refresh(high);
            }
        } else {
            t.right = this.update(t.right, v, delta);
            if (t.right && t.right.priority > t.priority) {
                const high = t.right;
                t.right = high.left;
                high.left = this.refresh(t);
                return this.refresh(high);
            }
        }
        return this.refresh(t);
    }
    add(v: number): void {
        this.root = this.update(this.root, v, 1);
    }
    remove(v: number): void {
        this.root = this.update(this.root, v, -1);
    }
    prefix(k: number): number {
        let total = 0,
            t = this.root;
        while (t && k > 0) {
            const left = t.left?.size ?? 0;
            if (k <= left) {
                t = t.left;
                continue;
            }
            const take = Math.min(k - left, t.count);
            total += (t.left?.sum ?? 0) + take * t.value;
            k -= left + take;
            t = t.right;
        }
        return total;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1800-1899/1825.Finding%20MK%20Average/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
