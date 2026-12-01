# 16. 最接近的三数之和

排序 · 中等　|　[力扣原题](https://leetcode.cn/problems/3sum-closest/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个长度为 <code>n</code> 的整数数组&nbsp;<code>nums</code><em>&nbsp;</em>和 一个整数&nbsp;<code>target</code>。</p>

<p>请你从 <code>nums</code><em> </em>中选出三个在 <strong>不同下标位置</strong> 的整数，使它们的和与&nbsp;<code>target</code>&nbsp;<strong>最接近</strong>。</p>

<p>返回这三个数的和。</p>

<p>假定每组输入只存在 <strong>恰好</strong> 一个解。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [-1,2,1,-4], target = 1
<strong>输出：</strong>2
<strong>解释：</strong>与 target 最接近的和是 2 (-1 + 2 + 1 = 2)。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [0,0,0], target = 1
<strong>输出：</strong>0
<strong>解释：</strong>与 target 最接近的和是 0（0 + 0 + 0 = 0）。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>3 &lt;= nums.length &lt;= 1000</code></li>
    <li><code>-1000 &lt;= nums[i] &lt;= 1000</code></li>
    <li><code>-10<sup>4</sup> &lt;= target &lt;= 10<sup>4</sup></code></li>
</ul>

## 解题思路

**排序 + 双指针**

若枚举所有三元组并记录与 $\textit{target}$ 最接近的和，时间复杂度为 $O(n^3)$。 $n \le 1000$，无法通过。

固定一个数后，问题退化为在剩余数组中找两个数，使其和最接近给定值。我们并不需要全部三元组，只要最接近 $\textit{target}$ 的那个和。将数组排序后：若当前和偏大，只能缩小右端；若偏小，只能增大左端；若恰好等于 $\textit{target}$，已经是最优。

因此枚举第一个数，在右侧用双指针按与 $\textit{target}$ 的大小夹逼，并维护最小偏差。题目保证答案唯一，不必处理重复。

## 解题过程

我们将数组排序，然后遍历数组，对于每个元素 $\textit{nums}[i]$，我们使用指针 $j$ 和 $k$ 分别指向 $i+1$ 和 $n-1$，计算三数之和，如果三数之和等于 $\textit{target}$，则直接返回 $\textit{target}$，否则根据与 $\textit{target}$ 的差值更新答案。如果三数之和大于 $\textit{target}$，则将 $k$ 向左移动一位，否则将 $j$ 向右移动一位。

时间复杂度 $O(n^2)$，空间复杂度 $O(\log n)$。其中 $n$ 为数组长度。

## TypeScript 答案

```ts
function threeSumClosest(nums: number[], target: number): number {
    nums.sort((a, b) => a - b);
    let ans: number = Infinity;
    const n = nums.length;
    for (let i = 0; i < n; ++i) {
        let j = i + 1;
        let k = n - 1;
        while (j < k) {
            const t: number = nums[i] + nums[j] + nums[k];
            if (t === target) {
                return t;
            }
            if (Math.abs(t - target) < Math.abs(ans - target)) {
                ans = t;
            }
            if (t > target) {
                --k;
            } else {
                ++j;
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0016.3Sum%20Closest/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
