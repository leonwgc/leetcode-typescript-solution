# 1680. 连接连续二进制数字

位运算 · 中等　|　[力扣原题](https://leetcode.cn/problems/concatenation-of-consecutive-binary-numbers/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数 <code>n</code> ，请你将 <code>1</code> 到 <code>n</code> 的二进制表示连接起来，并返回连接结果对应的 <strong>十进制</strong> 数字对 <code>10<sup>9</sup> + 7</code> 取余的结果。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>n = 1
<b>输出：</b>1
<strong>解释：</strong>二进制的 "1" 对应着十进制的 1 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>n = 3
<b>输出：</b>27
<strong>解释：</strong>二进制下，1，2 和 3 分别对应 "1" ，"10" 和 "11" 。
将它们依次连接，我们得到 "11011" ，对应着十进制的 27 。
</pre>

<p><strong>示例 3：</strong></p>

<pre><b>输入：</b>n = 12
<b>输出：</b>505379714
<b>解释：</b>连接结果为 "1101110010111011110001001101010111100" 。
对应的十进制数字为 118505380540 。
对 10<sup>9</sup> + 7 取余后，结果为 505379714 。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**位运算**

把 $1$ 到 $n$ 的二进制依次拼接再模 $10^9+7$， $n$ 达 $10^5$，不能真的拼字符串。接到 $i$ 时，相当于把已有结果左移 $i$ 的二进制位数再或上 $i$。

循环中 $\textit{ans} = (\textit{ans} \ll i.\texttt{bit\_length()} \mid i) \bmod (10^9+7)$。

## 解题过程

观察数字的连接规律，我们可以发现，当连接到第 $i$ 个数时，实际上是将前 $i-1$ 个数连接而成的结果 $\textit{ans}$ 往左移动一定的位数，然后再加上 $i$ 这个数，移动的位数是 $i$ 中二进制的位数。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为给定的整数。

## TypeScript 答案

```ts
function concatenatedBinary(n: number): number {
    const mod = 1_000_000_007;
    let ans = 0;
    for (let i = 1; i <= n; i++) {
        ans = (((ans * (1 << (32 - Math.clz32(i)))) % mod) + i) % mod;
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1600-1699/1680.Concatenation%20of%20Consecutive%20Binary%20Numbers/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
