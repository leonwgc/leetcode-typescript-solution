# 3835. 开销小于等于 K 的子数组数目

单调队列 · 中等　|　[力扣原题](https://leetcode.cn/problems/count-subarrays-with-cost-less-than-or-equal-to-k/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code>，和一个整数 <code>k</code>。</p>

<p>对于任意子数组 <code>nums[l..r]</code>，其 <strong>开销</strong>&nbsp;定义为：</p>

<p><code>cost = (max(nums[l..r]) - min(nums[l..r])) * (r - l + 1)</code>。</p>

<p>返回一个整数，表示 <code>nums</code> 中开销&nbsp;<strong>小于或等于</strong> <code>k</code> 的子数组数量。</p>

<p><strong>子数组</strong> 是数组中连续的 <strong>非空</strong> 元素序列。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,3,2], k = 4</span></p>

<p><strong>输出：</strong> <span class="example-io">5</span></p>

<p><strong>解释：</strong></p>

<p>考虑 <code>nums</code> 的所有子数组：</p>

<ul>
    <li><code>nums[0..0]</code>: <code>cost = (1 - 1) * 1 = 0</code></li>
    <li><code>nums[0..1]</code>: <code>cost = (3 - 1) * 2 = 4</code></li>
    <li><code>nums[0..2]</code>: <code>cost = (3 - 1) * 3 = 6</code></li>
    <li><code>nums[1..1]</code>: <code>cost = (3 - 3) * 1 = 0</code></li>
    <li><code>nums[1..2]</code>: <code>cost = (3 - 2) * 2 = 2</code></li>
    <li><code>nums[2..2]</code>: <code>cost = (2 - 2) * 1 = 0</code></li>
</ul>

<p>共有 5 个子数组的开销小于或等于 4。</p>
</div>

<p><strong class="example">示例 2:</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [5,5,5,5], k = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">10</span></p>

<p><strong>解释：</strong></p>

<p>对于 <code>nums</code> 的任何子数组，最大值和最小值都相同，因此开销始终为 0。</p>

<p>因此，<code>nums</code> 的每个子数组的开销都小于或等于 0。</p>

<p>对于长度为 4 的数组，子数组的总数为 <code>(4 * 5) / 2 = 10</code>。</p>
</div>

<p><strong class="example">示例 3:</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,3], k = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">3</span></p>

<p><strong>解释：</strong></p>

<p><code>nums</code> 中开销为 0 的子数组仅包含单元素子数组，共有 3 个。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>0 &lt;= k &lt;= 10<sup>15</sup></code></li>
</ul>

## 解题思路

**双端队列 + 枚举 + 双指针**

子数组代价为 $(\max-\min)\times$ 长度，计数代价 $\le k$ 的个数。 $n \le 10^5$，枚举左右端点并维护最值过慢。

窗口变长时 $\max-\min$ 与长度均不减，代价单调。固定右端后，合法左端是一段前缀。

用两个单调队列维护窗口最大、最小，左指针右移直到代价合法，则该右端贡献 $r-l+1$ 个子数组。

每个下标进出队列一次，总线性。

## 解题过程

我们注意到，如果一个子数组 $\textit{nums}[l..r]$ 的开销小于或等于 $k$，则对于任意 $l' \geq l$ 和 $r' \leq r$，子数组 $\textit{nums}[l'..r']$ 的开销也小于或等于 $k$。因此，我们可以枚举右端点 $r$，使用双指针维护满足条件的最小左端点 $l$，那么以 $r$ 结尾的满足条件的子数组数量为 $r - l + 1$，我们将其累加到答案中即可。

我们可以使用两个双端队列分别维护当前窗口内的最大值和最小值。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function countSubarrays(nums: number[], k: number): number {
    let ans = 0;
    const q1: number[] = [];
    const q2: number[] = [];
    let h1 = 0,
        t1 = 0;
    let h2 = 0,
        t2 = 0;
    let l = 0;
    for (let r = 0; r < nums.length; r++) {
        const x = nums[r];
        while (h1 < t1 && nums[q1[t1 - 1]] <= x) {
            t1--;
        }
        while (h2 < t2 && nums[q2[t2 - 1]] >= x) {
            t2--;
        }
        q1[t1++] = r;
        q2[t2++] = r;
        while (l < r && (nums[q1[h1]] - nums[q2[h2]]) * (r - l + 1) > k) {
            l++;
            if (q1[h1] < l) {
                h1++;
            }
            if (q2[h2] < l) {
                h2++;
            }
        }
        ans += r - l + 1;
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3800-3899/3835.Count%20Subarrays%20With%20Cost%20Less%20Than%20or%20Equal%20to%20K/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
