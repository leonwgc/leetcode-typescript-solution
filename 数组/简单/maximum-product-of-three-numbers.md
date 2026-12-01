# 628. 三个数的最大乘积

数组 · 简单　|　[力扣原题](https://leetcode.cn/problems/maximum-product-of-three-numbers/)　|　[返回本类目录](../README.md)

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

**一次遍历**

方法一付出排序的 $O(n \log n)$。乘积只依赖最小两个与最大三个数，一次遍历（或 `nlargest`）维护这五个极值即可降到线性。

## 解题过程

我们可以不用对数组进行排序，而是维护五个变量，其中 $\textit{mi1}$ 和 $\textit{mi2}$ 表示数组中最小的两个数，而 $\textit{mx1}$, $\textit{mx2}$ 和 $\textit{mx3}$ 表示数组中最大的三个数。

最后返回 $\max(\textit{mi1} \times \textit{mi2} \times \textit{mx1}, \textit{mx1} \times \textit{mx2} \times \textit{mx3})$ 即可。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为数组长度。

## TypeScript 答案

```ts
function maximumProduct(nums: number[]): number {
    const inf = 1 << 30;
    let mi1 = inf,
        mi2 = inf;
    let mx1 = -inf,
        mx2 = -inf,
        mx3 = -inf;
    for (const x of nums) {
        if (x < mi1) {
            mi2 = mi1;
            mi1 = x;
        } else if (x < mi2) {
            mi2 = x;
        }
        if (x > mx1) {
            mx3 = mx2;
            mx2 = mx1;
            mx1 = x;
        } else if (x > mx2) {
            mx3 = mx2;
            mx2 = x;
        } else if (x > mx3) {
            mx3 = x;
        }
    }
    return Math.max(mi1 * mi2 * mx1, mx1 * mx2 * mx3);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0628.Maximum%20Product%20of%20Three%20Numbers/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
