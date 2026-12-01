# 1755. 最接近目标值的子序列和

中途相遇 · 困难　|　[力扣原题](https://leetcode.cn/problems/closest-subsequence-sum/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 和一个目标值 <code>goal</code> 。</p>

<p>你需要从 <code>nums</code> 中选出一个子序列，使子序列元素总和最接近 <code>goal</code> 。也就是说，如果子序列元素和为 <code>sum</code> ，你需要 <strong>最小化绝对差</strong> <code>abs(sum - goal)</code> 。</p>

<p>返回 <code>abs(sum - goal)</code> 可能的 <strong>最小值</strong> 。</p>

<p>注意，数组的子序列是通过移除原始数组中的某些元素（可能全部或无）而形成的数组。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>nums = [5,-7,3,5], goal = 6
<strong>输出：</strong>0
<strong>解释：</strong>选择整个数组作为选出的子序列，元素和为 6 。
子序列和与目标值相等，所以绝对差为 0 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>nums = [7,-9,15,-2], goal = -5
<strong>输出：</strong>1
<strong>解释：</strong>选出子序列 [7,-9,-2] ，元素和为 -4 。
绝对差为 abs(-4 - (-5)) = abs(1) = 1 ，是可能的最小值。
</pre>

<p><strong>示例 3：</strong></p>

<pre><strong>输入：</strong>nums = [1,2,3], goal = -7
<strong>输出：</strong>7
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 40</code></li>
    <li><code>-10<sup>7</sup> &lt;= nums[i] &lt;= 10<sup>7</sup></code></li>
    <li><code>-10<sup>9</sup> &lt;= goal &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**折半枚举与二分**

任意子序列和可拆成左右半区的两个子集和。对一个左和 x，只需在右侧寻找最接近 goal−x 的数。

## 解题过程

独立枚举两侧的子集和，排序右侧。在每个左和的二分插入位置及其前一个位置比较绝对误差，保留最小值。

## TypeScript 答案

```ts
function minAbsDifference(nums: number[], goal: number): number {
    const mid = nums.length >> 1,
        left = subsetGroups(nums.slice(0, mid)).flat(),
        right = subsetGroups(nums.slice(mid))
            .flat()
            .sort((a, b) => a - b);
    let best = Math.abs(goal);
    for (const x of left) {
        const i = lowerBound(right, goal - x);
        if (i < right.length) best = Math.min(best, Math.abs(goal - x - right[i]));
        if (i > 0) best = Math.min(best, Math.abs(goal - x - right[i - 1]));
    }
    return best;
}
function lowerBound(a: number[], value: number): number {
    let l = 0,
        r = a.length;
    while (l < r) {
        const m = (l + r) >>> 1;
        if (a[m] < value) l = m + 1;
        else r = m;
    }
    return l;
}
function subsetGroups(values: number[]): number[][] {
    const groups: number[][] = Array.from({ length: values.length + 1 }, () => []);
    groups[0].push(0);
    for (let i = 0; i < values.length; i++)
        for (let j = i; j >= 0; j--)
            for (const v of groups[j]) groups[j + 1].push(v + values[i]);
    return groups;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1700-1799/1755.Closest%20Subsequence%20Sum/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
