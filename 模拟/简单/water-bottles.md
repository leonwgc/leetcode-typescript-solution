# 1518. 换水问题

模拟 · 简单　|　[力扣原题](https://leetcode.cn/problems/water-bottles/)　|　[返回本类目录](../README.md)

## 题目

<p>超市正在促销，你可以用 <code>numExchange</code> 个空水瓶从超市兑换一瓶水。最开始，你一共购入了 <code>numBottles</code> 瓶水。</p>

<p>如果喝掉了水瓶中的水，那么水瓶就会变成空的。</p>

<p>给你两个整数 <code>numBottles</code> 和 <code>numExchange</code> ，返回你 <strong>最多</strong> 可以喝到多少瓶水。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><strong><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1500-1599/1518.Water%20Bottles/images/sample_1_1875.png" style="height: 240px; width: 480px;" /></strong></p>

<pre>
<strong>输入：</strong>numBottles = 9, numExchange = 3
<strong>输出：</strong>13
<strong>解释：</strong>你可以用 <code>3</code> 个空瓶兑换 1 瓶水。
所以最多能喝到 9 + 3 + 1 = 13 瓶水。
</pre>

<p><strong>示例 2：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1500-1599/1518.Water%20Bottles/images/sample_2_1875.png" style="height: 240px; width: 790px;" /></p>

<pre>
<strong>输入：</strong>numBottles = 15, numExchange = 4
<strong>输出：</strong>19
<strong>解释：</strong>你可以用 <code>4</code> 个空瓶兑换 1 瓶水。
所以最多能喝到 15 + 3 + 1 = 19 瓶水。
</pre>

<p>&nbsp;</p>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= numBottles &lt;= 100</code></li>
    <li><code>2 &lt;= numExchange &lt;= 100</code></li>
</ul>

## 解题思路

**模拟**

喝完的空瓶可按 $\textit{numExchange}$ 个兑换一瓶新酒，问总共能喝多少瓶。数值上限不大，按轮次模拟兑换即可，无需闭式。

先喝掉手上的 $\textit{numBottles}$ 瓶。每当空瓶数不少于兑换阈值，就拿出 $\textit{numExchange}$ 个空瓶换回一瓶，喝完后又多一个空瓶，净减少 $\textit{numExchange}-1$ 个空瓶并给答案加一。直到不够兑换为止。

## 解题过程

我们可以直接模拟整个过程。

初始时，我们有 $\textit{numBottles}$ 瓶水，因此可以喝到 `ans = numBottles` 瓶水，然后得到 $\textit{numBottles}$ 个空瓶子。

接下来，如果我们有 $\textit{numExchange}$ 个空瓶子，那么我们可以用它们兑换一瓶水并喝掉，此时我们剩余的空瓶子数量为 `numBottles - numExchange + 1`，然后我们累加喝到的水的数量，即 $\textit{ans} = \textit{ans} + 1$。

最后，返回 $\textit{ans}$ 即可。

时间复杂度 $O(\frac{\textit{numBottles}}{\textit{numExchange}})$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function numWaterBottles(numBottles: number, numExchange: number): number {
    let ans = numBottles;
    for (; numBottles >= numExchange; ++ans) {
        numBottles -= numExchange - 1;
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1500-1599/1518.Water%20Bottles/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
