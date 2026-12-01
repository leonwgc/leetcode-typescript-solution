# 628. 三个数的最大乘积

排序 · 简单　|　[力扣原题](https://leetcode.cn/problems/maximum-product-of-three-numbers/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整型数组 <code>nums</code>。</p>

<p>在数组中找出由三个数组成的 <strong>最大</strong> 乘积，并返回这个 <strong>最大</strong> 乘积。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,-3]
<strong>输出：</strong>-6
<strong>解释：</strong>只有三个数字 1、2 和 -3，因此最大乘积是 1 * 2 * -3 = -6。</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,3,4]
<strong>输出：</strong>24
<strong>解释：</strong>最大的乘积来自三个最大的数字：2 * 3 * 4 = 24。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = [-1,-2,-3]
<strong>输出：</strong>-6
<strong>解释：</strong>只有三个数字 -1、-2 和 -3，因此最大乘积是 (-1) * (-2) * (-3) = -6。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>3 &lt;= nums.length &lt;=&nbsp;10<sup>4</sup></code></li>
    <li><code>-1000 &lt;= nums[i] &lt;= 1000</code></li>
</ul>

## 解题思路

**排序 + 分类讨论**

三个数乘积的最大者，可能来自三个最大正数，也可能来自两个绝对值很大的负数再乘最大正数。 $n\le 10^4$，排序后分类即可。

排序后比较 $\textit{nums}[-1]\times \textit{nums}[-2]\times \textit{nums}[-3]$ 与 $\textit{nums}[-1]\times \textit{nums}[0]\times \textit{nums}[1]$，覆盖全正、全负与正负并存。

## 解题过程

我们先对数组 $\textit{nums}$ 进行排序，接下来分两种情况讨论：

- 如果 $\textit{nums}$ 中全是非负数或者全是非正数，那么答案即为最后三个数的乘积，即 $\textit{nums}[n-1] \times \textit{nums}[n-2] \times \textit{nums}[n-3]$；
- 如果 $\textit{nums}$ 中既有正数也有负数，那么答案可能是两个最小负数和一个最大整数的乘积，即 $\textit{nums}[n-1] \times \textit{nums}[0] \times \textit{nums}[1]$；也可能是最后三个数的乘积，即 $\textit{nums}[n-1] \times \textit{nums}[n-2] \times \textit{nums}[n-3]$。

最后返回两种情况的最大值即可。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 为数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function maximumProduct(nums: number[]): number {
    nums.sort((a, b) => a - b);
    const n = nums.length;
    const a = nums[n - 1] * nums[n - 2] * nums[n - 3];
    const b = nums[n - 1] * nums[0] * nums[1];
    return Math.max(a, b);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0628.Maximum%20Product%20of%20Three%20Numbers/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
