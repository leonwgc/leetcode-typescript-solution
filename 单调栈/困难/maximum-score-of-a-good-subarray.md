# 1793. 好子数组的最大分数

单调栈 · 困难　|　[力扣原题](https://leetcode.cn/problems/maximum-score-of-a-good-subarray/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> <strong>（下标从 0 开始）</strong>和一个整数 <code>k</code> 。</p>

<p>一个子数组 <code>(i, j)</code> 的 <strong>分数</strong> 定义为 <code>min(nums[i], nums[i+1], ..., nums[j]) * (j - i + 1)</code> 。一个 <strong>好</strong> 子数组的两个端点下标需要满足 <code>i &lt;= k &lt;= j</code> 。</p>

<p>请你返回 <strong>好</strong> 子数组的最大可能 <strong>分数</strong> 。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>nums = [1,4,3,7,4,5], k = 3
<b>输出：</b>15
<b>解释：</b>最优子数组的左右端点下标是 (1, 5) ，分数为 min(4,3,7,4,5) * (5-1+1) = 3 * 5 = 15 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>nums = [5,5,4,5,4,1,1,1], k = 0
<b>输出：</b>20
<b>解释：</b>最优子数组的左右端点下标是 (0, 4) ，分数为 min(5,5,4,5,4) * (4-0+1) = 4 * 5 = 20 。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 2 * 10<sup>4</sup></code></li>
    <li><code>0 &lt;= k &lt; nums.length</code></li>
</ul>

## 解题思路

**单调栈**

好子数组必须覆盖下标 $k$，分数为长度乘区间最小值。 $n\le 10^5$，不能枚举所有覆盖 $k$ 的区间。

改以每个位置作为最小值：单调栈求出左右第一个更小元，得到它能控制的最大区间；若该区间仍覆盖 $k$，则用 $v\times\textit{width}$ 更新答案。

## 解题过程

我们可以枚举 $\textit{nums}$ 中的每个元素 $\textit{nums}[i]$ 作为子数组的最小值，利用单调栈找出其左边第一个小于 $\textit{nums}[i]$ 的位置 $\textit{left}[i]$ 和右边第一个小于等于 $\textit{nums}[i]$ 的位置 $\textit{right}[i]$，则以 $\textit{nums}[i]$ 为最小值的子数组的分数为 $\textit{nums}[i] \times (\textit{right}[i] - \textit{left}[i] - 1)$。

需要注意的是，只有当左右边界 $\textit{left}[i]$ 和 $\textit{right}[i]$ 满足 $\textit{left}[i]+1 \leq k \leq \textit{right}[i]-1$ 时，答案才有可能更新。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function maximumScore(nums: number[], k: number): number {
    const n = nums.length;
    const left: number[] = Array(n).fill(-1);
    const right: number[] = Array(n).fill(n);
    const stk: number[] = [];
    for (let i = 0; i < n; ++i) {
        while (stk.length && nums[stk.at(-1)] >= nums[i]) {
            stk.pop();
        }
        if (stk.length) {
            left[i] = stk.at(-1);
        }
        stk.push(i);
    }
    stk.length = 0;
    for (let i = n - 1; ~i; --i) {
        while (stk.length && nums[stk.at(-1)] > nums[i]) {
            stk.pop();
        }
        if (stk.length) {
            right[i] = stk.at(-1);
        }
        stk.push(i);
    }
    let ans = 0;
    for (let i = 0; i < n; ++i) {
        if (left[i] + 1 <= k && k <= right[i] - 1) {
            ans = Math.max(ans, nums[i] * (right[i] - left[i] - 1));
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1700-1799/1793.Maximum%20Score%20of%20a%20Good%20Subarray/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
