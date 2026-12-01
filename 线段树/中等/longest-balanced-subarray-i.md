# 3719. 最长平衡子数组 I

线段树 · 中等　|　[力扣原题](https://leetcode.cn/problems/longest-balanced-subarray-i/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code>。</p>

<p>如果子数组中&nbsp;<strong class="something">不同偶数&nbsp;</strong>的数量等于&nbsp;<strong class="something">不同奇数&nbsp;</strong>的数量，则称该&nbsp;<strong class="something">子数组&nbsp;</strong>是&nbsp;<strong class="something">平衡的&nbsp;</strong>。</p>

<p>返回&nbsp;<strong class="something">最长&nbsp;</strong>平衡子数组的长度。</p>

<p><strong class="something">子数组&nbsp;</strong>是数组中连续且&nbsp;<strong class="something">非空&nbsp;</strong>的一段元素序列。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">nums = [2,5,4,3]</span></p>

<p><strong>输出:</strong> <span class="example-io">4</span></p>

<p><strong>解释:</strong></p>

<ul>
    <li>最长平衡子数组是 <code>[2, 5, 4, 3]</code>。</li>
    <li>它有 2 个不同的偶数 <code>[2, 4]</code> 和 2 个不同的奇数 <code>[5, 3]</code>。因此，答案是 4 。</li>
</ul>
</div>

<p><strong class="example">示例 2:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">nums = [3,2,2,5,4]</span></p>

<p><strong>输出:</strong> <span class="example-io">5</span></p>

<p><strong>解释:</strong></p>

<ul>
    <li>最长平衡子数组是 <code>[3, 2, 2, 5, 4]</code>&nbsp;。</li>
    <li>它有 2 个不同的偶数 <code>[2, 4]</code> 和 2 个不同的奇数 <code>[3, 5]</code>。因此，答案是 5。</li>
</ul>
</div>

<p><strong class="example">示例 3:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">nums = [1,2,3,2]</span></p>

<p><strong>输出:</strong> <span class="example-io">3</span></p>

<p><strong>解释:</strong></p>

<ul>
    <li>最长平衡子数组是 <code>[2, 3, 2]</code>。</li>
    <li>它有 1 个不同的偶数 <code>[2]</code> 和 1 个不同的奇数 <code>[3]</code>。因此，答案是 3。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong class="something">提示:</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 1500</code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**哈希表 + 枚举**

平衡只统计不同偶数与不同奇数的个数，重复值不应重复计数。约束允许 $O(n^2)$：固定左端点向右扫描，用集合记录已出现值，仅在首次出现时更新奇偶计数。

## 解题过程

我们可以枚举子数组的左端点 $i$，然后从左端点开始向右枚举右端点 $j$，在枚举的过程中使用一个哈希表 $\textit{vis}$ 来记录子数组中出现过的数字，同时使用一个长度为 $2$ 的数组 $\textit{cnt}$ 来分别记录子数组中不同偶数和不同奇数的数量。当 $\textit{cnt}[0] = \textit{cnt}[1]$ 时，更新答案 $\textit{ans} = \max(\textit{ans}, j - i + 1)$。

时间复杂度 $O(n^2)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function longestBalanced(nums: number[]): number {
    const n = nums.length;
    let ans = 0;
    for (let i = 0; i < n; ++i) {
        const vis = new Set<number>();
        const cnt: number[] = Array(2).fill(0);
        for (let j = i; j < n; ++j) {
            if (!vis.has(nums[j])) {
                vis.add(nums[j]);
                ++cnt[nums[j] & 1];
            }
            if (cnt[0] === cnt[1]) {
                ans = Math.max(ans, j - i + 1);
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3700-3799/3719.Longest%20Balanced%20Subarray%20I/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
