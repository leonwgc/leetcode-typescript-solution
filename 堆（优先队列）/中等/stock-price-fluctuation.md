# 2034. 股票价格波动

堆（优先队列） · 中等　|　[力扣原题](https://leetcode.cn/problems/stock-price-fluctuation/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一支股票价格的数据流。数据流中每一条记录包含一个 <strong>时间戳</strong>&nbsp;和该时间点股票对应的 <strong>价格</strong>&nbsp;。</p>

<p>不巧的是，由于股票市场内在的波动性，股票价格记录可能不是按时间顺序到来的。某些情况下，有的记录可能是错的。如果两个有相同时间戳的记录出现在数据流中，前一条记录视为错误记录，后出现的记录 <b>更正</b>&nbsp;前一条错误的记录。</p>

<p>请你设计一个算法，实现：</p>

<ul>
    <li><strong>更新 </strong>股票在某一时间戳的股票价格，如果有之前同一时间戳的价格，这一操作将&nbsp;<strong>更正</strong>&nbsp;之前的错误价格。</li>
    <li>找到当前记录里 <b>最新股票价格</b>&nbsp;。<strong>最新股票价格</strong>&nbsp;定义为时间戳最晚的股票价格。</li>
    <li>找到当前记录里股票的 <strong>最高价格</strong>&nbsp;。</li>
    <li>找到当前记录里股票的 <strong>最低价格</strong>&nbsp;。</li>
</ul>

<p>请你实现&nbsp;<code>StockPrice</code>&nbsp;类：</p>

<ul>
    <li><code>StockPrice()</code>&nbsp;初始化对象，当前无股票价格记录。</li>
    <li><code>void update(int timestamp, int price)</code>&nbsp;在时间点 <code>timestamp</code>&nbsp;更新股票价格为 <code>price</code>&nbsp;。</li>
    <li><code>int current()</code>&nbsp;返回股票 <strong>最新价格</strong>&nbsp;。</li>
    <li><code>int maximum()</code>&nbsp;返回股票 <strong>最高价格</strong>&nbsp;。</li>
    <li><code>int minimum()</code>&nbsp;返回股票 <strong>最低价格</strong>&nbsp;。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>
["StockPrice", "update", "update", "current", "maximum", "update", "maximum", "update", "minimum"]
[[], [1, 10], [2, 5], [], [], [1, 3], [], [4, 2], []]
<strong>输出：</strong>
[null, null, null, 5, 10, null, 5, null, 2]

<strong>解释：</strong>
StockPrice stockPrice = new StockPrice();
stockPrice.update(1, 10); // 时间戳为 [1] ，对应的股票价格为 [10] 。
stockPrice.update(2, 5);  // 时间戳为 [1,2] ，对应的股票价格为 [10,5] 。
stockPrice.current();     // 返回 5 ，最新时间戳为 2 ，对应价格为 5 。
stockPrice.maximum();     // 返回 10 ，最高价格的时间戳为 1 ，价格为 10 。
stockPrice.update(1, 3);  // 之前时间戳为 1 的价格错误，价格更新为 3 。
                          // 时间戳为 [1,2] ，对应股票价格为 [3,5] 。
stockPrice.maximum();     // 返回 5 ，更正后最高价格为 5 。
stockPrice.update(4, 2);  // 时间戳为 [1,2,4] ，对应价格为 [3,5,2] 。
stockPrice.minimum();     // 返回 2 ，最低价格时间戳为 4 ，价格为 2 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= timestamp, price &lt;= 10<sup>9</sup></code></li>
    <li><code>update</code>，<code>current</code>，<code>maximum</code>&nbsp;和&nbsp;<code>minimum</code>&nbsp;<strong>总</strong> 调用次数不超过&nbsp;<code>10<sup>5</sup></code>&nbsp;。</li>
    <li><code>current</code>，<code>maximum</code>&nbsp;和&nbsp;<code>minimum</code>&nbsp;被调用时，<code>update</code>&nbsp;操作 <strong>至少</strong>&nbsp;已经被调用过 <strong>一次</strong>&nbsp;。</li>
</ul>

## 解题思路

**双堆与延迟删除**

同一时间戳的价格可以修订，真正有效的价格以映射中最新记录为准。最高与最低价格分别用堆查询。

## 解题过程

更新时向两个堆写入新记录，并维护最大时间戳。取极值时弹出与映射不一致的过期堆顶，当前价直接查最大时间戳。

## TypeScript 答案

```ts
class StockPrice {
    private prices = new Map<number, number>();
    private latest = -Infinity;
    private low = new BinaryHeap<number[]>((a, b) => a[1] < b[1]);
    private high = new BinaryHeap<number[]>((a, b) => a[1] > b[1]);
    update(timestamp: number, price: number): void {
        this.latest = Math.max(this.latest, timestamp);
        this.prices.set(timestamp, price);
        this.low.push([timestamp, price]);
        this.high.push([timestamp, price]);
    }
    current(): number {
        return this.prices.get(this.latest)!;
    }
    private valid(heap: BinaryHeap<number[]>): number {
        while (this.prices.get(heap.peek()[0]) !== heap.peek()[1]) heap.pop();
        return heap.peek()[1];
    }
    maximum(): number {
        return this.valid(this.high);
    }
    minimum(): number {
        return this.valid(this.low);
    }
}
class BinaryHeap<T> {
    private items: T[] = [];
    constructor(private before: (a: T, b: T) => boolean) {}
    get size(): number {
        return this.items.length;
    }
    peek(): T {
        return this.items[0];
    }
    push(value: T): void {
        const a = this.items;
        let i = a.length;
        a.push(value);
        while (i > 0) {
            const p = (i - 1) >> 1;
            if (!this.before(value, a[p])) break;
            a[i] = a[p];
            i = p;
        }
        a[i] = value;
    }
    pop(): T {
        const a = this.items,
            first = a[0],
            last = a.pop()!;
        if (!a.length) return first;
        let i = 0;
        while (i * 2 + 1 < a.length) {
            let j = i * 2 + 1;
            if (j + 1 < a.length && this.before(a[j + 1], a[j])) j++;
            if (!this.before(a[j], last)) break;
            a[i] = a[j];
            i = j;
        }
        a[i] = last;
        return first;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2000-2099/2034.Stock%20Price%20Fluctuation/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
