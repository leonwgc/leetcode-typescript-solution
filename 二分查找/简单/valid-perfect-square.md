# 367. 有效的完全平方数

二分查找 · 简单　|　[力扣原题](https://leetcode.cn/problems/valid-perfect-square/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个正整数 <code>num</code> 。如果 <code>num</code> 是一个完全平方数，则返回 <code>true</code> ，否则返回 <code>false</code> 。</p>

<p><strong>完全平方数</strong> 是一个可以写成某个整数的平方的整数。换句话说，它可以写成某个整数和自身的乘积。</p>

<p>不能使用任何内置的库函数，如&nbsp; <code>sqrt</code> 。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入：</strong>num = 16
<strong>输出：</strong>true
<strong>解释：</strong>返回 true ，因为 4 * 4 = 16 且 4 是一个整数。
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>num = 14
<strong>输出：</strong>false
<strong>解释：</strong>返回 false ，因为 3.742 * 3.742 = 14 但 3.742 不是一个整数。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= num &lt;= 2<sup>31</sup> - 1</code></li>
</ul>

## 解题思路

**二分查找**

判断 $\textit{num}$ 是否完全平方。从 $1$ 扫到 $\sqrt{\textit{num}}$ 为 $O(\sqrt n)$。在值域上对 $x^2$ 二分即可。

在 $[1,\textit{num}]$ 中找最小的 $x$ 使 $x^2\ge \textit{num}$，再检查是否相等。代码用 `bisect_left` 配 $x\mapsto x^2$。

## 解题过程

我们可以使用二分查找来解决这个问题。定义二分查找的左边界 $l = 1$，右边界 $r = \textit{num}$，然后在 $[l, r]$ 的范围内查找满足 $x^2 \geq \textit{num}$ 的最小整数 $x$。最后，如果 $x^2 = \textit{num}$，则说明 $\textit{num}$ 是一个完全平方数。

时间复杂度 $O(\log n)$，空间复杂度 $O(1)$。其中 $n$ 是给定的数字。

## TypeScript 答案

```ts
function isPerfectSquare(num: number): boolean {
    let [l, r] = [1, num];
    while (l < r) {
        const mid = (l + r) >> 1;
        if (mid >= num / mid) {
            r = mid;
        } else {
            l = mid + 1;
        }
    }
    return l * l === num;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0367.Valid%20Perfect%20Square/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
