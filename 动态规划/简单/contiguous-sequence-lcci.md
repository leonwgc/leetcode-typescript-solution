# 面试题 16.17. 连续数列

动态规划 · 简单　|　[力扣原题](https://leetcode.cn/problems/contiguous-sequence-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数组（有正数有负数），找出总和最大的连续数列，并返回总和。</p>

<p><strong>示例：</strong></p>

<pre><strong>输入：</strong> [-2,1,-3,4,-1,2,1,-5,4]
<strong>输出：</strong> 6
<strong>解释：</strong> 连续子数组 [4,-1,2,1] 的和最大，为 6。
</pre>

<p><strong>进阶：</strong></p>

<p>如果你已经实现复杂度为 O(<em>n</em>) 的解法，尝试使用更为精妙的分治法求解。</p>

## 解题思路

**动态规划**

最大子段和。枚举左右端点再求和是立方或平方，数组很长时不合适。

以 $i$ 结尾的最佳段，要么接上 $i-1$ 的最佳段，要么独自从 $i$ 开始，即 Kadane。

滚动 $f=\max(f,0)+x$，并维护全局最大。空间 $O(1)$，与「只依赖上一位置」一致。

## 解题过程

我们定义 $f[i]$ 表示以 $\textit{nums}[i]$ 结尾的连续子数组的最大和，那么状态转移方程为：

$$
f[i] = \max(f[i-1], 0) + \textit{nums}[i]
$$

其中 $f[0] = \textit{nums}[0]$。

答案为 $\max\limits_{i=0}^{n-1}f[i]$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组长度。

我们注意到 $f[i]$ 只与 $f[i-1]$ 有关，所以我们可以用一个变量 $f$ 来表示 $f[i-1]$，从而将空间复杂度降低到 $O(1)$。

## TypeScript 答案

```ts
function maxSubArray(nums: number[]): number {
    let [ans, f] = [-Infinity, -Infinity];
    for (const x of nums) {
        f = Math.max(f, 0) + x;
        ans = Math.max(ans, f);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/16.17.Contiguous%20Sequence/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
