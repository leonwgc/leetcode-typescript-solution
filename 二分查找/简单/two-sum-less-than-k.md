# 1099. 小于 K 的两数之和

二分查找 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/two-sum-less-than-k/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 和整数 <code>k</code> ，返回最大和 <code>sum</code> ，满足存在 <code>i < j</code> 使得 <code>nums[i] + nums[j] = sum</code> 且 <code>sum < k</code> 。如果没有满足此等式的 <code>i,j</code> 存在，则返回 <code>-1</code> 。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [34,23,1,24,75,33,54,8], k = 60
<strong>输出：</strong>58
<strong>解释：</strong>
34 和 24 相加得到 58，58 小于 60，满足题意。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [10,20,30], k = 15
<strong>输出：</strong>-1
<strong>解释：</strong>
我们无法找到和小于 15 的两个元素。</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= nums.length <= 100</code></li>
    <li><code>1 <= nums[i] <= 1000</code></li>
    <li><code>1 <= k <= 2000</code></li>
</ul>

## 解题思路

**排序 + 二分查找**

小于 $k$ 的最大两数之和，枚举一对是平方级。排序后对每个 $x$ 找小于 $k-x$ 的最大右端，可用二分。

对下标 $i$，在 $(i,n)$ 上 `bisect_left` 定位 $k-x$，前一个位置若仍大于 $i$ 则更新答案。

无合法对时保持 $-1$。

## 解题过程

我们可以先对数组 $\textit{nums}$ 进行排序，初始化答案为 $-1$。

接下来，我们枚举数组中的每个元素 $\textit{nums}[i]$，并在数组中寻找满足 $\textit{nums}[j] + \textit{nums}[i] \lt k$ 的最大的 $\textit{nums}[j]$。这里我们可以使用二分查找来加速寻找过程。如果找到了这样的 $\textit{nums}[j]$，那么我们就可以更新答案，即 $\textit{ans} = \max(\textit{ans}, \textit{nums}[i] + \textit{nums}[j])$。

枚举结束后，返回答案即可。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function twoSumLessThanK(nums: number[], k: number): number {
    nums.sort((a, b) => a - b);
    let ans = -1;
    for (let i = 0, j = nums.length - 1; i < j;) {
        const s = nums[i] + nums[j];
        if (s < k) {
            ans = Math.max(ans, s);
            ++i;
        } else {
            --j;
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1099.Two%20Sum%20Less%20Than%20K/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
