# 3578. 统计极差最大为 K 的分割方式数

单调队列 · 中等　|　[力扣原题](https://leetcode.cn/problems/count-partitions-with-max-min-difference-at-most-k/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 和一个整数 <code>k</code>。你的任务是将 <code>nums</code> 分割成一个或多个&nbsp;<strong>非空&nbsp;</strong>的连续子段，使得每个子段的&nbsp;<strong>最大值&nbsp;</strong>与&nbsp;<strong>最小值&nbsp;</strong>之间的差值&nbsp;<strong>不超过</strong> <code>k</code>。</p>

<p>返回在此条件下将 <code>nums</code> 分割的总方法数。</p>

<p>由于答案可能非常大，返回结果需要对 <code>10<sup>9</sup> + 7</code> 取余数。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [9,4,1,3,7], k = 4</span></p>

<p><strong>输出：</strong> <span class="example-io">6</span></p>

<p><strong>解释：</strong></p>

<p>共有 6 种有效的分割方式，使得每个子段中的最大值与最小值之差不超过 <code>k = 4</code>：</p>

<ul>
    <li><code>[[9], [4], [1], [3], [7]]</code></li>
    <li><code>[[9], [4], [1], [3, 7]]</code></li>
    <li><code>[[9], [4], [1, 3], [7]]</code></li>
    <li><code>[[9], [4, 1], [3], [7]]</code></li>
    <li><code>[[9], [4, 1], [3, 7]]</code></li>
    <li><code>[[9], [4, 1, 3], [7]]</code></li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [3,3,4], k = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p>共有 2 种有效的分割方式，满足给定条件：</p>

<ul>
    <li><code>[[3], [3], [4]]</code></li>
    <li><code>[[3, 3], [4]]</code></li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= nums.length &lt;= 5 * 10<sup>4</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>0 &lt;= k &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**单调队列与动态规划**

令 dp[r] 为前 r 个数的分割方案数。最后一段最大最小值之差满足限制时，其起点形成连续区间，可以对这段 dp 做前缀和求和。

## 解题过程

用两个单调队列跟踪窗口的最大最小值，移动左界直至满足限制。以 r 为末端时累加所有合法起点对应的方案数，并维护模意义下的前缀和。

## TypeScript 答案

```ts
function countPartitions(nums: number[], k: number): number {
    const mod = 1000000007,
        high: number[] = [],
        low: number[] = [],
        prefix = [1];
    let hi = 0,
        lo = 0,
        left = 0,
        ways = 1;
    for (let r = 0; r < nums.length; r++) {
        while (high.length > hi && nums[high[high.length - 1]] <= nums[r]) high.pop();
        while (low.length > lo && nums[low[low.length - 1]] >= nums[r]) low.pop();
        high.push(r);
        low.push(r);
        while (nums[high[hi]] - nums[low[lo]] > k) {
            if (high[hi] === left) hi++;
            if (low[lo] === left) lo++;
            left++;
        }
        ways = (prefix[r] - (left ? prefix[left - 1] : 0) + mod) % mod;
        prefix.push((prefix[r] + ways) % mod);
    }
    return ways;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3500-3599/3578.Count%20Partitions%20With%20Max-Min%20Difference%20at%20Most%20K/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
