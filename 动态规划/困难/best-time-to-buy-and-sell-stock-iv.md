# 188. 买卖股票的最佳时机 IV

动态规划 · 困难　|　[力扣原题](https://leetcode.cn/problems/best-time-to-buy-and-sell-stock-iv/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组&nbsp;<code>prices</code> 和一个整数 <code>k</code> ，其中 <code>prices[i]</code> 是某支给定的股票在第 <code>i</code><em> </em>天的价格。</p>

<p>设计一个算法来计算你所能获取的最大利润。你最多可以完成 <code>k</code> 笔交易。也就是说，你最多可以买 <code>k</code> 次，卖 <code>k</code> 次。</p>

<p><strong>注意：</strong>你不能同时参与多笔交易（你必须在再次购买前出售掉之前的股票）。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入：</strong>k = 2, prices = [2,4,1]
<strong>输出：</strong>2
<strong>解释：</strong>在第 1 天 (股票价格 = 2) 的时候买入，在第 2 天 (股票价格 = 4) 的时候卖出，这笔交易所能获得利润 = 4-2 = 2 。</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>k = 2, prices = [3,2,6,5,0,3]
<strong>输出：</strong>7
<strong>解释：</strong>在第 2 天 (股票价格 = 2) 的时候买入，在第 3 天 (股票价格 = 6) 的时候卖出, 这笔交易所能获得利润 = 6-2 = 4 。
     随后，在第 5 天 (股票价格 = 0) 的时候买入，在第 6 天 (股票价格 = 3) 的时候卖出, 这笔交易所能获得利润 = 3-0 = 3 。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= k &lt;= 100</code></li>
    <li><code>1 &lt;= prices.length &lt;= 1000</code></li>
    <li><code>0 &lt;= prices[i] &lt;= 1000</code></li>
</ul>

## 解题思路

**动态规划**

方法一是递归记忆化。改成自底向上： $f[i][j][0/1]$ 表示到第 $i$ 天、已买入 $j$ 次、是否持有的最大利润。第 $0$ 天买入记为 $-\textit{prices}[0]$，之后按「卖出 / 继续空仓 / 买入 / 继续持有」转移，与搜索同一状态空间。

## 解题过程

我们也可以使用动态规划的方法，定义 $f[i][j][k]$ 表示到第 $i$ 天时，最多交易 $j$ 次（这里我们规定交易次数等于买入次数），且当前持有股票的状态为 $k$ 时，所能获得的最大利润。初始时 $f[i][j][k]=0$。答案即为 $f[n - 1][k][0]$。

当 $i = 0$ 时，股票价格为 $\textit{prices}[0]$，那么对任意 $j \in [1, k]$，我们有 $f[0][j][1] = -\textit{prices}[0]$，表示第 $0$ 天买入股票，此时利润为 $-\textit{prices}[0]$。

当 $i \gt 0$ 时：

- 如果第 $i$ 天不持有股票，可能是第 $i-1$ 天持有股票并且在第 $i$ 天卖出；或者第 $i-1$ 天没持有股票并且第 $i$ 天不进行任何操作。因此 $f[i][j][0] = \max(f[i - 1][j][1] + \textit{prices}[i], f[i - 1][j][0])$；
- 如果第 $i$ 天持有股票，可能是第 $i-1$ 天没持有股票并且在第 $i$ 天买入；或者第 $i-1$ 天持有股票并且第 $i$ 天不进行任何操作。因此 $f[i][j][1] = \max(f[i - 1][j - 1][0] - \textit{prices}[i], f[i - 1][j][1])$。

综上，当 $i \gt 0$ 时，我们可以得到状态转移方程：

$$
\begin{aligned}
f[i][j][0] &= \max(f[i - 1][j][1] + \textit{prices}[i], f[i - 1][j][0]) \\
f[i][j][1] &= \max(f[i - 1][j - 1][0] - \textit{prices}[i], f[i - 1][j][1])
\end{aligned}
$$

最后答案即为 $f[n - 1][k][0]$。

时间复杂度 $O(nk)$，空间复杂度 $O(nk)$。其中 $n$ 和 $k$ 分别为数组 $\textit{prices}$ 的长度和 $k$ 的值。

## TypeScript 答案

```ts
function maxProfit(k: number, prices: number[]): number {
    const n = prices.length;
    const f = Array.from({ length: n }, () =>
        Array.from({ length: k + 1 }, () => Array.from({ length: 2 }, () => 0)),
    );
    for (let j = 1; j <= k; ++j) {
        f[0][j][1] = -prices[0];
    }
    for (let i = 1; i < n; ++i) {
        for (let j = 1; j <= k; ++j) {
            f[i][j][0] = Math.max(f[i - 1][j][1] + prices[i], f[i - 1][j][0]);
            f[i][j][1] = Math.max(f[i - 1][j - 1][0] - prices[i], f[i - 1][j][1]);
        }
    }
    return f[n - 1][k][0];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0188.Best%20Time%20to%20Buy%20and%20Sell%20Stock%20IV/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
