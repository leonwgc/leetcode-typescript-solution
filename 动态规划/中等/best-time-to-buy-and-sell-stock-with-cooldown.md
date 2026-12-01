# 309. 买卖股票的最佳时机含冷冻期

动态规划 · 中等　|　[力扣原题](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-with-cooldown/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数组<meta charset="UTF-8" /><code>prices</code>，其中第&nbsp;<em>&nbsp;</em><code>prices[i]</code>&nbsp;表示第&nbsp;<code>i</code>&nbsp;天的股票价格 。​</p>

<p>设计一个算法计算出最大利润。在满足以下约束条件下，你可以尽可能地完成更多的交易（多次买卖一支股票）:</p>

<ul>
    <li>卖出股票后，你无法在第二天买入股票 (即冷冻期为 1 天)。</li>
</ul>

<p><strong>注意：</strong>你不能同时参与多笔交易（你必须在再次购买前出售掉之前的股票）。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<pre>
<strong>输入:</strong> prices = [1,2,3,0,2]
<strong>输出: </strong>3
<strong>解释:</strong> 对应的交易状态为: [买入, 卖出, 冷冻期, 买入, 卖出]</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入:</strong> prices = [1]
<strong>输出:</strong> 0
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= prices.length &lt;= 5000</code></li>
    <li><code>0 &lt;= prices[i] &lt;= 1000</code></li>
</ul>

## 解题思路

**动态规划**

方法一从末尾填了一张后缀表。同样的选择也可以从左往右写： $f[i][0/1]$ 为前 $i$ 天结束时不持有/持有的最大利润。不持有由「继续空仓」或「今日卖出」转移；持有由「继续持有」或「冷却结束后买入」转移，买入只能接 $f[i-2][0]$。

自左向右填表，答案为最后一天空仓。时间仍为 $O(n)$。

## 解题过程

我们也可以用动态规划的方法求解。

我们定义 $f[i][j]$ 表示到第 $i$ 天，且状态为 $j$ 时，能够获得的最大利润。其中 $j$ 的取值为 $0, 1$，分别表示当前不持有股票和持有股票。初始时 $f[0][0] = 0$, $f[0][1] = -\textit{prices}[0]$。

当 $i \geq 1$ 时，如果当前不持有股票，那么 $f[i][0]$ 可以由 $f[i - 1][0]$ 和 $f[i - 1][1] + \textit{prices}[i]$ 转移得到，即 $f[i][0] = \max(f[i - 1][0], f[i - 1][1] + \textit{prices}[i])$；如果当前持有股票，那么 $f[i][1]$ 可以由 $f[i - 1][1]$ 和 $f[i - 2][0] - \textit{prices}[i]$ 转移得到，即 $f[i][1] = \max(f[i - 1][1], f[i - 2][0] - \textit{prices}[i])$。最终答案为 $f[n - 1][0]$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{prices}$ 的长度。

## TypeScript 答案

```ts
function maxProfit(prices: number[]): number {
    const n = prices.length;
    const f: number[][] = Array.from({ length: n }, () => Array.from({ length: 2 }, () => 0));
    f[0][1] = -prices[0];
    for (let i = 1; i < n; ++i) {
        f[i][0] = Math.max(f[i - 1][0], f[i - 1][1] + prices[i]);
        f[i][1] = Math.max(f[i - 1][1], (i > 1 ? f[i - 2][0] : 0) - prices[i]);
    }
    return f[n - 1][0];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0309.Best%20Time%20to%20Buy%20and%20Sell%20Stock%20with%20Cooldown/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
