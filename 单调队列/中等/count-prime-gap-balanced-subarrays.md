# 3589. 计数质数间隔平衡子数组

单调队列 · 中等　|　[力扣原题](https://leetcode.cn/problems/count-prime-gap-balanced-subarrays/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数组&nbsp;<code>nums</code>&nbsp;和一个整数&nbsp;<code>k</code>。</p>

<p><strong>子数组</strong> 被称为 <strong>质数间隔平衡</strong>，如果：</p>

<ul>
    <li>其包含 <strong>至少两个质数</strong>，并且</li>
    <li>该 <strong>子数组</strong> 中 <strong>最大</strong> 和 <strong>最小</strong> 质数的差小于或等于 <code>k</code>。</li>
</ul>

<p>返回 <code>nums</code> 中质数间隔平衡子数组的数量。</p>

<p><strong>注意：</strong></p>

<ul>
    <li><strong>子数组</strong> 是数组中连续的 <strong>非空</strong> 元素序列。</li>
    <li>质数是大于 1 的自然数，它只有两个因数，即 1 和它本身。</li>
</ul>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>nums = [1,2,3], k = 1</span></p>

<p><span class="example-io"><b>输出：</b>2</span></p>

<p><strong>解释：</strong></p>

<p>质数间隔平衡子数组有：</p>

<ul>
    <li><code>[2,3]</code>：包含 2 个质数（2 和 3），最大值 - 最小值 = <code>3 - 2 = 1 &lt;= k</code>。</li>
    <li><code>[1,2,3]</code>：包含 2 个质数（2 和 3）最大值 - 最小值 = <code>3 - 2 = 1 &lt;= k</code>。</li>
</ul>

<p>因此，答案为 2。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>nums = [2,3,5,7], k = 3</span></p>

<p><strong>输出：</strong><span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<p>质数间隔平衡子数组有：</p>

<ul>
    <li><code>[2,3]</code>：包含 2 个质数（2 和 3），最大值 - 最小值 = <code>3 - 2 = 1 &lt;= k</code>.</li>
    <li><code>[2,3,5]</code>：包含 3&nbsp;个质数（2，3 和 5），最大值 - 最小值 = <code>5 - 2 = 3 &lt;= k</code>.</li>
    <li><code>[3,5]</code>：包含 2 个质数（3&nbsp;和 5），最大值 - 最小值&nbsp;=&nbsp;<code>5 - 3 = 2 &lt;= k</code>.</li>
    <li><code>[5,7]</code>：包含 2 个质数（5&nbsp;和 7），最大值 - 最小值 = <code>7 - 5 = 2 &lt;= k</code>.</li>
</ul>

<p>因此，答案为 4。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 5 * 10<sup>4</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 5 * 10<sup>4</sup></code></li>
    <li><code>0 &lt;= k &lt;= 5 * 10<sup>4</sup></code></li>
</ul>

## 解题思路

**双单调队列与滑动窗口**

维护质数最大值和最小值的两个单调队列，得到极差合法的最早起点。起点还必须不晚于倒数第二个质数的位置。

## 解题过程

先筛出质数。扩展右端时只把质数位置入队，极差超限便移动左界；以右端结尾的合格数量是从左界到倒数第二个质数位置的起点数。

## TypeScript 答案

```ts
function primeSubarray(nums: number[], k: number): number {
    const limit = nums.reduce((a, b) => Math.max(a, b), 0),
        prime = new Uint8Array(limit + 1).fill(1);
    prime[0] = prime[1] = 0;
    for (let p = 2; p * p <= limit; p++)
        if (prime[p]) for (let j = p * p; j <= limit; j += p) prime[j] = 0;
    const high: number[] = [],
        low: number[] = [];
    let hi = 0,
        lo = 0,
        l = 0,
        last = -1,
        prev = -1,
        count = 0;
    for (let r = 0; r < nums.length; r++) {
        if (prime[nums[r]]) {
            prev = last;
            last = r;
            while (high.length > hi && nums[high[high.length - 1]] <= nums[r]) high.pop();
            while (low.length > lo && nums[low[low.length - 1]] >= nums[r]) low.pop();
            high.push(r);
            low.push(r);
            while (nums[high[hi]] - nums[low[lo]] > k) {
                if (high[hi] === l) hi++;
                if (low[lo] === l) lo++;
                l++;
            }
        }
        count += Math.max(0, prev - l + 1);
    }
    return count;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3500-3599/3589.Count%20Prime-Gap%20Balanced%20Subarrays/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
