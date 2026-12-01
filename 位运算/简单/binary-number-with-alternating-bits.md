# 693. 交替位二进制数

位运算 · 简单　|　[力扣原题](https://leetcode.cn/problems/binary-number-with-alternating-bits/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个正整数，检查它的二进制表示是否总是 0、1 交替出现：换句话说，就是二进制表示中相邻两位的数字永不相同。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>n = 5
<strong>输出：</strong>true
<strong>解释：</strong>5 的二进制表示是：101
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 7
<strong>输出：</strong>false
<strong>解释：</strong>7 的二进制表示是：111.</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>n = 11
<strong>输出：</strong>false
<strong>解释：</strong>11 的二进制表示是：1011.</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 2<sup>31</sup> - 1</code></li>
</ul>

## 解题思路

**位运算**

模拟是 $O(\log n)$。 $n\oplus(n\gg 1)$ 若各位交替会变成一串 $1$，再与 $n+1$ 相与应为 $0$，常数时间判定。

## 解题过程

假设 $01$ 交替出现，那么我们可以通过错位异或将尾部全部转为 $1$，加 $1$ 可以得到 $2$ 的幂次的一个数 $n$（ $n$ 中只有一个位是 $1$），接着利用 $n \& (n + 1)$ 可以消除最后一位的 $1$。

此时判断是否为 $0$，若是，说明假设成立，是 $01$ 交替串。

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function hasAlternatingBits(n: number): boolean {
    n ^= n >> 1;
    return (n & (n + 1)) === 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0693.Binary%20Number%20with%20Alternating%20Bits/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
