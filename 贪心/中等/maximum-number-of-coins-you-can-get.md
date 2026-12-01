# 1561. 你可以获得的最大硬币数目

贪心 · 中等　|　[力扣原题](https://leetcode.cn/problems/maximum-number-of-coins-you-can-get/)　|　[返回本类目录](../README.md)

## 题目

<p>有 3n 堆数目不一的硬币，你和你的朋友们打算按以下方式分硬币：</p>

<ul>
    <li>每一轮中，你将会选出 <strong>任意</strong> 3 堆硬币（不一定连续）。</li>
    <li>Alice 将会取走硬币数量最多的那一堆。</li>
    <li>你将会取走硬币数量第二多的那一堆。</li>
    <li>Bob 将会取走最后一堆。</li>
    <li>重复这个过程，直到没有更多硬币。</li>
</ul>

<p>给你一个整数数组 <code>piles</code> ，其中 <code>piles[i]</code> 是第 <code>i</code> 堆中硬币的数目。</p>

<p>返回你可以获得的最大硬币数目。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>piles = [2,4,1,2,7,8]
<strong>输出：</strong>9
<strong>解释：</strong>选出 (2, 7, 8) ，Alice 取走 8 枚硬币的那堆，你取走 <strong>7</strong> 枚硬币的那堆，Bob 取走最后一堆。
选出 (1, 2, 4) , Alice 取走 4 枚硬币的那堆，你取走 <strong>2</strong> 枚硬币的那堆，Bob 取走最后一堆。
你可以获得的最大硬币数目：7 + 2 = 9.
考虑另外一种情况，如果选出的是 (1, <strong>2</strong>, 8) 和 (2, <strong>4</strong>, 7) ，你就只能得到 2 + 4 = 6 枚硬币，这不是最优解。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>piles = [2,4,5]
<strong>输出：</strong>4
</pre>

<p><strong>示例 3：</strong></p>

<pre><strong>输入：</strong>piles = [9,8,7,6,5,1,2,3,4]
<strong>输出：</strong>18
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>3 &lt;= piles.length &lt;= 10^5</code></li>
    <li><code>piles.length % 3 == 0</code></li>
    <li><code>1 &lt;= piles[i] &lt;= 10^4</code></li>
</ul>

## 解题思路

**贪心 + 排序**

三人每次各取一堆，Alice 拿当前最大、我们拿次大、Bob 拿最小，求我们的总和。 $n$ 达 $10^5$，不能按轮模拟比较。

排序后 Bob 固定拿走最小的三分之一。剩余堆从左到右交替给 Alice 和我们，我们拿到的是从下标 $n/3$ 起每隔一个的那些。对其求和即可。

## 解题过程

为了让我们获得的硬币数量最多，我们可以贪心地让 Bob 拿走最少的 $n$ 堆硬币。我们每次先让 Alice 拿走最多的一堆硬币，然后让我们拿走第二多的一堆硬币，依次循环，直到没有硬币可拿。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 是硬币堆数。

## TypeScript 答案

```ts
function maxCoins(piles: number[]): number {
    piles.sort((a, b) => a - b);
    let ans = 0;
    for (let i = piles.length / 3; i < piles.length; i += 2) {
        ans += piles[i];
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1500-1599/1561.Maximum%20Number%20of%20Coins%20You%20Can%20Get/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
