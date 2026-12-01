# 1201. 丑数 III

组合数学 · 中等　|　[力扣原题](https://leetcode.cn/problems/ugly-number-iii/)　|　[返回本类目录](../README.md)

## 题目

<p>丑数是可以被&nbsp;<code>a</code>&nbsp;<strong>或</strong>&nbsp;<code>b</code>&nbsp;<strong>或</strong> <code>c</code>&nbsp;整除的 <strong>正整数</strong> 。</p>

<p>给你四个整数：<code>n</code> 、<code>a</code> 、<code>b</code> 、<code>c</code> ，请你设计一个算法来找出第&nbsp;<code>n</code>&nbsp;个丑数。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>n = 3, a = 2, b = 3, c = 5
<strong>输出：</strong>4
<strong>解释：</strong>丑数序列为 2, 3, 4, 5, 6, 8, 9, 10... 其中第 3 个是 4。</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 4, a = 2, b = 3, c = 4
<strong>输出：</strong>6
<strong>解释：</strong>丑数序列为 2, 3, 4, 6, 8, 9, 10, 12... 其中第 4 个是 6。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>n = 5, a = 2, b = 11, c = 13
<strong>输出：</strong>10
<strong>解释：</strong>丑数序列为 2, 4, 6, 8, 10, 11, 12, 13... 其中第 5 个是 10。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n, a, b, c &lt;= 10<sup>9</sup></code></li>
    <li><code>1 &lt;= a * b * c &lt;= 10<sup>18</sup></code></li>
    <li>本题结果在&nbsp;<code>[1,&nbsp;2 * 10<sup>9</sup>]</code>&nbsp;的范围内</li>
</ul>

## 解题思路

**二分查找 + 容斥原理**

按从小到大枚举丑数需要生成约 $n$ 个候选， $n$ 可达 $10^9$，无法在时限内完成。

小于等于 $x$ 的丑数个数随 $x$ 单调不减，因此第 $n$ 个丑数是使该计数至少为 $n$ 的最小 $x$。计数本身可用容斥在 $O(1)$ 内求出：并上 $a,b,c$ 的倍数，再减去两两最小公倍数的倍数，加上三者最小公倍数的倍数。

为此在 $[1, 2\times 10^9]$ 上二分 $x$，中点用容斥判断是否已覆盖至少 $n$ 个丑数。答案范围由题目保证，无需枚举具体丑数。

## 解题过程

我们可以将题目转换为：找到最小的正整数 $x$，使得小于等于 $x$ 的丑数个数恰好为 $n$ 个。

对于一个正整数 $x$，能被 $a$ 整除的数有 $\left\lfloor \frac{x}{a} \right\rfloor$ 个，能被 $b$ 整除的数有 $\left\lfloor \frac{x}{b} \right\rfloor$ 个，能被 $c$ 整除的数有 $\left\lfloor \frac{x}{c} \right\rfloor$ 个，能被 $a$ 和 $b$ 同时整除的数有 $\left\lfloor \frac{x}{\textit{lcm}(a, b)} \right\rfloor$ 个，能被 $a$ 和 $c$ 同时整除的数有 $\left\lfloor \frac{x}{\textit{lcm}(a, c)} \right\rfloor$ 个，能被 $b$ 和 $c$ 同时整除的数有 $\left\lfloor \frac{x}{\textit{lcm}(b, c)} \right\rfloor$ 个，能被 $a$, $b$ 和 $c$ 同时整除的数有 $\left\lfloor \frac{x}{\textit{lcm}(a, b, c)} \right\rfloor$ 个。根据容斥原理，小于等于 $x$ 的丑数个数为：

$$
\left\lfloor \frac{x}{a} \right\rfloor + \left\lfloor \frac{x}{b} \right\rfloor + \left\lfloor \frac{x}{c} \right\rfloor - \left\lfloor \frac{x}{\textit{lcm}(a, b)} \right\rfloor - \left\lfloor \frac{x}{\textit{lcm}(a, c)} \right\rfloor - \left\lfloor \frac{x}{\textit{lcm}(b, c)} \right\rfloor + \left\lfloor \frac{x}{\textit{lcm}(a, b, c)} \right\rfloor
$$

我们可以使用二分查找的方法找到最小的正整数 $x$，使得小于等于 $x$ 的丑数个数恰好为 $n$ 个。

定义二分查找的左边界为 $l=1$，右边界为 $r=2 \times 10^9$，其中 $2 \times 10^9$ 是题目给定的最大值。在二分查找的每一步中，我们找出中间数 $\textit{mid}$，如果小于等于 $\textit{mid}$ 的丑数个数大于等于 $n$，那么说明最小的正整数 $x$ 落在 $[l,\textit{mid}]$ 区间内，否则落在 $[\textit{mid}+1,r]$ 区间内。在二分查找的过程中，我们需要不断更新小于等于 $\textit{mid}$ 的丑数个数，直到找到最小的正整数 $x$。

时间复杂度 $O(\log m)$，空间复杂度 $O(1)$。其中 $m = 2 \times 10^9$。

## TypeScript 答案

```ts
function nthUglyNumber(n: number, a: number, b: number, c: number): number {
    const ab = lcm(BigInt(a), BigInt(b));
    const bc = lcm(BigInt(b), BigInt(c));
    const ac = lcm(BigInt(a), BigInt(c));
    const abc = lcm(BigInt(a), bc);
    let l = 1n;
    let r = BigInt(2e9);
    while (l < r) {
        const mid = (l + r) >> 1n;
        const count =
            mid / BigInt(a) +
            mid / BigInt(b) +
            mid / BigInt(c) -
            mid / ab -
            mid / bc -
            mid / ac +
            mid / abc;
        if (count >= BigInt(n)) {
            r = mid;
        } else {
            l = mid + 1n;
        }
    }
    return Number(l);
}

function gcd(a: bigint, b: bigint): bigint {
    return b === 0n ? a : gcd(b, a % b);
}

function lcm(a: bigint, b: bigint): bigint {
    return (a * b) / gcd(a, b);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1201.Ugly%20Number%20III/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
