# 901. 股票价格跨度

数据流 · 中等　|　[力扣原题](https://leetcode.cn/problems/online-stock-span/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一种算法，收集某支股票的每日价格报价，并返回该股票当前日期的 <strong>价格跨度</strong>。</p>

<p>股票在某一天的&nbsp;<strong>价格跨度&nbsp;</strong>是指：从当天开始向前，连续的股票价格小于或等于当天价格的最大天数。</p>

<ul>
    <li>例如，如果股票过去四天的价格为 <code>[7,2,1,2]</code>，今天的价格为 <code>2</code>，那么今天的价格跨度为 <code>4</code>，因为从今天开始向前，有连续 4&nbsp;天的股票价格小于或等于 2。</li>
    <li>同样，如果股票过去四天的价格为 <code>[7,34,1,2]</code>，今天的价格为 <code>8</code>，那么今天的价格跨度为 <code>3</code>，因为从今天开始向前，有连续 3 天的股票价格小于或等于 8。</li>
</ul>

<p>实现 <code>StockSpanner</code> 类：</p>

<ul>
    <li><code>StockSpanner()</code> 初始化该类的对象。</li>
    <li><code>int next(int price)</code> 给定今天的股票价格 <code>price</code>，返回今天股票价格的 <strong>价格跨度</strong>。</li>
</ul>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入</strong>
["StockSpanner", "next", "next", "next", "next", "next", "next", "next"]
[[], [100], [80], [60], [70], [60], [75], [85]]
<strong>输出</strong>
[null, 1, 1, 1, 2, 1, 4, 6]

<strong>解释</strong>
StockSpanner stockSpanner = new StockSpanner();
stockSpanner.next(100); // 返回 1
stockSpanner.next(80);  // 返回 1
stockSpanner.next(60);  // 返回 1
stockSpanner.next(70);  // 返回 2
stockSpanner.next(60);  // 返回 1
stockSpanner.next(75);  // 返回 4，因为包含今天在内的最后 4 天的价格都小于或等于今天的价格 75。
stockSpanner.next(85);  // 返回 6
</pre>

<p>&nbsp;</p>

<p><strong>约束条件：</strong></p>

<ul>
    <li><code>1 &lt;= price &lt;= 10<sup>5</sup></code></li>
    <li>最多会调用 <code>10<sup>4</sup></code> 次 <code>next</code>。</li>
</ul>

## 解题思路

**单调栈**

每次查询若从当日向前扫描，直到遇到更大价格，则调用次数较多时合计为平方级。已经被更早价格覆盖的连续段不必重算：若栈顶价格不超过当日 $\textit{price}$，其跨度可以并入当日。

为此维护价格从栈底到栈顶单调递减的栈，元素为 $(\textit{price}, \textit{cnt})$。弹出并累加后入栈，每个价格至多进出一次，单次查询均摊常数。

## 解题过程

根据题目描述，我们可以知道，对于当日价格 $\textit{price}$，从这个价格开始往前找，找到第一个比这个价格大的价格，这两个价格的下标差 $\textit{cnt}$ 就是当日价格的跨度。

这实际上是经典的单调栈模型，找出左侧第一个比当前元素大的元素。

我们维护一个从栈底到栈顶价格单调递减的栈，栈中每个元素存放的是 $(\textit{price}, \textit{cnt})$ 数据对，其中 $\textit{price}$ 表示价格，而 $\textit{cnt}$ 表示当前价格的跨度。

出现价格 $\textit{price}$ 时，我们将其与栈顶元素进行比较，如果栈顶元素的价格小于等于 $\textit{price}$，则将当日价格的跨度 $\textit{cnt}$ 加上栈顶元素的跨度，然后将栈顶元素出栈，直到栈顶元素的价格大于 $\textit{price}$，或者栈为空为止。

最后将 $(\textit{price}, \textit{cnt})$ 入栈，返回 $\textit{cnt}$ 即可。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是调用 `next(price)` 的次数。

## TypeScript 答案

```ts
class StockSpanner {
    private stk: number[][];

    constructor() {
        this.stk = [];
    }

    next(price: number): number {
        let cnt = 1;
        while (this.stk.length && this.stk.at(-1)[0] <= price) {
            cnt += this.stk.pop()[1];
        }
        this.stk.push([price, cnt]);
        return cnt;
    }
}

/**
 * Your StockSpanner object will be instantiated and called as such:
 * var obj = new StockSpanner()
 * var param_1 = obj.next(price)
 */
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0900-0999/0901.Online%20Stock%20Span/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
