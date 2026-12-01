# 3658. 奇数和与偶数和的最大公约数

数论 · 简单　|　[力扣原题](https://leetcode.cn/problems/gcd-of-odd-and-even-sums/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数 <code>n</code>。请你计算以下两个值的&nbsp;<strong>最大公约数</strong>（GCD）：</p>

<ul>
    <li>
    <p><code>sumOdd</code>：最小的&nbsp;<code>n</code> 个正奇数的总和。</p>
    </li>
    <li>
    <p><code>sumEven</code>：最小的&nbsp;<code>n</code> 个正偶数的总和。</p>
    </li>
</ul>

<p>返回 <code>sumOdd</code> 和 <code>sumEven</code> 的 GCD。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 4</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>前 4 个奇数的总和 <code>sumOdd = 1 + 3 + 5 + 7 = 16</code></li>
    <li>前 4 个偶数的总和 <code>sumEven = 2 + 4 + 6 + 8 = 20</code></li>
</ul>

<p>因此，<code>GCD(sumOdd, sumEven) = GCD(16, 20) = 4</code>。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 5</span></p>

<p><strong>输出：</strong> <span class="example-io">5</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>前 5 个奇数的总和 <code>sumOdd = 1 + 3 + 5 + 7 + 9 = 25</code></li>
    <li>前 5 个偶数的总和 <code>sumEven = 2 + 4 + 6 + 8 + 10 = 30</code></li>
</ul>

<p>因此，<code>GCD(sumOdd, sumEven) = GCD(25, 30) = 5</code>。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 1000</code></li>
</ul>

## 解题思路

**数学**

前 $n$ 个奇数之和为 $n^2$，前 $n$ 个偶数之和为 $n(n+1)$。二者的公约数至少含因子 $n$。

$n$ 与 $n+1$ 互质，故 $\gcd(n^2,n(n+1))=n$。无需枚举或调用通用 $\gcd$。

直接返回 $n$。

## 解题过程

前 $n$ 个奇数的总和为 $n^2$，而前 $n$ 个偶数的总和为 $n(n + 1)$。这两者的最大公约数至少为 $n$，又由于 $n$ 和 $n + 1$ 互质，因此答案就是 $n$。

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function gcdOfOddEvenSums(n: number): number {
    return n;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3600-3699/3658.GCD%20of%20Odd%20and%20Even%20Sums/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
