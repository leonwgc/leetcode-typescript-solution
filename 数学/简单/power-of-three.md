# 326. 3 的幂

数学 · 简单　|　[力扣原题](https://leetcode.cn/problems/power-of-three/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数，写一个函数来判断它是否是 3&nbsp;的幂次方。如果是，返回 <code>true</code> ；否则，返回 <code>false</code> 。</p>

<p>整数 <code>n</code> 是 3 的幂次方需满足：存在整数 <code>x</code> 使得 <code>n == 3<sup>x</sup></code></p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>n = 27
<strong>输出：</strong>true
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 0
<strong>输出：</strong>false
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>n = 9
<strong>输出：</strong>true
</pre>

<p><strong>示例 4：</strong></p>

<pre>
<strong>输入：</strong>n = 45
<strong>输出：</strong>false
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>-2<sup>31</sup> &lt;= n &lt;= 2<sup>31</sup> - 1</code></li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong>你能不使用循环或者递归来完成本题吗？</p>

## 解题思路

**数学**

试除需 $O(\log n)$ 次除法。 $32$ 位内最大 $3$ 的幂为 $3^{19}=1162261467$，正整数 $n$ 为 $3$ 的幂当且仅当它整除该值。一次取模即可。

## 解题过程

如果 $n$ 是 $3$ 的幂，那么 $n$ 最大是 $3^{19} = 1162261467$，因此我们只需要判断 $n$ 是否是 $3^{19}$ 的约数即可。

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function isPowerOfThree(n: number): boolean {
    return n > 0 && 1162261467 % n == 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0326.Power%20of%20Three/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
