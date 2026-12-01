# 2413. 最小偶倍数

数论 · 简单　|　[力扣原题](https://leetcode.cn/problems/smallest-even-multiple/)　|　[返回本类目录](../README.md)

## 题目

给你一个正整数 <code>n</code> ，返回 <code>2</code><em> </em>和<em> </em><code>n</code> 的最小公倍数（正整数）。
<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>n = 5
<strong>输出：</strong>10
<strong>解释：</strong>5 和 2 的最小公倍数是 10 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>n = 6
<strong>输出：</strong>6
<strong>解释：</strong>6 和 2 的最小公倍数是 6 。注意数字会是它自身的倍数。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 150</code></li>
</ul>

## 解题思路

**数学**

$n \le 150$，求 $2$ 与 $n$ 的最小公倍数。若 $n$ 为偶数，则自身已是 $2$ 的倍数；否则乘 $2$。常数时间即可。

## 解题过程

如果 $n$ 为偶数，那么 $2$ 和 $n$ 的最小公倍数就是 $n$ 本身。否则， $2$ 和 $n$ 的最小公倍数就是 $n \times 2$。

时间复杂度 $O(1)$。

## TypeScript 答案

```ts
function smallestEvenMultiple(n: number): number {
    return n % 2 === 0 ? n : n * 2;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2400-2499/2413.Smallest%20Even%20Multiple/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
