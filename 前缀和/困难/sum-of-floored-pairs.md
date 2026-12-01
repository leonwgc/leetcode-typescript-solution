# 1862. 向下取整数对和

前缀和 · 困难　|　[力扣原题](https://leetcode.cn/problems/sum-of-floored-pairs/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> ，请你返回所有下标对 <code>0 &lt;= i, j &lt; nums.length</code> 的 <code>floor(nums[i] / nums[j])</code> 结果之和。由于答案可能会很大，请你返回答案对<code>10<sup>9</sup> + 7</code> <strong>取余</strong> 的结果。</p>

<p>函数 <code>floor()</code> 返回输入数字的整数部分。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>nums = [2,5,9]
<b>输出：</b>10
<strong>解释：</strong>
floor(2 / 5) = floor(2 / 9) = floor(5 / 9) = 0
floor(2 / 2) = floor(5 / 5) = floor(9 / 9) = 1
floor(5 / 2) = 2
floor(9 / 2) = 4
floor(9 / 5) = 1
我们计算每一个数对商向下取整的结果并求和得到 10 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>nums = [7,7,7,7,7,7,7]
<b>输出：</b>49
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**值域前缀和 + 优化枚举**

求 $\sum_{i,j}\lfloor \textit{nums}[i]/\textit{nums}[j]\rfloor$。枚举数对为 $O(n^2)$， $n\le 10^5$ 不可行。

值域不超过 $10^5$，先对值做频次前缀和。枚举分母 $y$ 与商 $d$，落在 $[dy,dy+y)$ 的分子个数可由前缀和一次取出，再乘 $\textit{cnt}[y]\cdot d$。调和级数枚举总复杂度 $O(M \log M)$。

## 解题过程

我们先统计数组 $\textit{nums}$ 中每个元素出现的次数，记录在数组 $\textit{cnt}$ 中，然后计算数组 $\textit{cnt}$ 的前缀和，记录在数组 $s$ 中，即 $s[i]$ 表示小于等于 $i$ 的元素的个数。

接下来，我们枚举分母 $y$ 以及商 $d$，利用前缀和数组计算得到分子的个数 $s[\min(mx, d \times y + y - 1)] - s[d \times y - 1]$，其中 $mx$ 表示数组 $\textit{nums}$ 中的最大值。那么，我们将分子的个数，乘以分母的个数 $\textit{cnt}[y]$，再乘以商 $d$，就可以得到所有满足条件的分式的值，将这些值累加起来，就可以得到答案。

时间复杂度 $O(M \log M)$，空间复杂度 $O(M)$。其中 $M$ 表示数组 $\textit{nums}$ 中的最大值。

## TypeScript 答案

```ts
function sumOfFlooredPairs(nums: number[]): number {
    const mx = Math.max(...nums);
    const cnt: number[] = Array(mx + 1).fill(0);
    const s: number[] = Array(mx + 1).fill(0);
    for (const x of nums) {
        ++cnt[x];
    }
    for (let i = 1; i <= mx; ++i) {
        s[i] = s[i - 1] + cnt[i];
    }
    let ans = 0;
    const mod = 1e9 + 7;
    for (let y = 1; y <= mx; ++y) {
        if (cnt[y]) {
            for (let d = 1; d * y <= mx; ++d) {
                ans += cnt[y] * d * (s[Math.min((d + 1) * y - 1, mx)] - s[d * y - 1]);
                ans %= mod;
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1800-1899/1862.Sum%20of%20Floored%20Pairs/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
