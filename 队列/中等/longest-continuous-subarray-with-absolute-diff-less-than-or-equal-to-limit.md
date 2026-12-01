# 1438. 绝对差不超过限制的最长连续子数组

队列 · 中等　|　[力扣原题](https://leetcode.cn/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 和一个整数 <code>limit</code>。</p>

<p>请你返回&nbsp;<strong>最长非空子数组&nbsp;</strong>的长度，要求该&nbsp;<strong>子数组&nbsp;</strong>中&nbsp;<strong>任意两个元素&nbsp;</strong>之间的差的&nbsp;<strong>绝对值&nbsp;</strong>都&nbsp;<strong>小于或等于</strong> <code>limit</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [8,2,4,7], limit = 4</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p>检查所有子数组，计算每个子数组中任意两个元素之间的最大绝对差：<br />
<code>[8]</code> 的最大绝对差为 <code>|8-8| = 0 &lt;= 4</code>。<br />
<code>[8,2]</code> 的最大绝对差为 <code>|8-2| = 6 &gt; 4</code>。<br />
<code>[8,2,4]</code> 的最大绝对差为 <code>|8-2| = 6 &gt; 4</code>。<br />
<code>[8,2,4,7]</code> 的最大绝对差为 <code>|8-2| = 6 &gt; 4</code>。<br />
<code>[2]</code> 的最大绝对差为 <code>|2-2| = 0 &lt;= 4</code>。<br />
<code>[2,4]</code> 的最大绝对差为 <code>|4-2| = 2 &lt;= 4</code>。<br />
<code>[2,4,7]</code> 的最大绝对差为 <code>|7-2| = 5 &gt; 4</code>。注意，元素对 <code>(2, 7)</code> 并不相邻，但仍然需要进行比较。<br />
<code>[4]</code> 的最大绝对差为 <code>|4-4| = 0 &lt;= 4</code>。<br />
<code>[4,7]</code> 的最大绝对差为 <code>|7-4| = 3 &lt;= 4</code>。<br />
<code>[7]</code> 的最大绝对差为 <code>|7-7| = 0 &lt;= 4</code>。<br />
因此，最长子数组的长度为 2。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [10,1,2,4,7,2], limit = 5</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<p>子数组 <code>[2,4,7,2]</code> 满足条件，因为其中任意两个元素之间的绝对差都不超过 <code>5</code>，最大绝对差为 <code>|7-2| = 5</code>。</p>

<p>该子数组无法向左扩展，因为 <code>[1,2,4,7,2]</code> 包含元素对 <code>(1, 7)</code>，其绝对差为 <code>|7-1| = 6 &gt; 5</code>。因此，最长子数组的长度为 4。</p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [4,2,2,2,4,4,2,2], limit = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">3</span></p>

<p><strong>解释：</strong></p>

<p>由于 <code>limit = 0</code>，子数组中任意两个元素都必须相等，因此只有由相同元素连续组成的子数组才满足条件。</p>

<p>满足条件的最长子数组为 <code>[2,2,2]</code>，长度为 3。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>0 &lt;= limit &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**滑动窗口 + 双向队列**

方法一、二都带对数因子。窗口最大、最小本身可用两个单调双端队列在摊还 $O(1)$ 内维护，右端扩张、左端在差值超限时收缩，总体线性。

## 解题过程

我们可以使用双向队列维护窗口内的最大值和最小值。我们维护两个双向队列，分别存储窗口内的最大值和最小值的下标。定义两个指针 $l$ 和 $r$ 分别指向窗口的左边界和右边界。

每次向右移动右边界 $r$，判断最大值队列的队尾下标对应的元素是否小于当前元素，如果小于，则将队尾元素出队，直到最大值队列的队尾元素对应的元素不小于当前元素。同理，判断最小值队列的队尾下标对应的元素是否大于当前元素，如果大于，则将队尾元素出队，直到最小值队列的队尾元素对应的元素不大于当前元素。然后，将当前元素的下标入队。

如果最大值队列的队首元素和最小值队列的队首元素的差值大于 $\textit{limit}$，则向右移动左边界 $l$，然后如果最大值队列的队首元素小于 $l$，则将最大值队列的队首元素出队，如果最小值队列的队首元素小于 $l$，则将最小值队列的队首元素出队。

答案为 $n - l$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function longestSubarray(nums: number[], limit: number): number {
    const n = nums.length;
    let [h1, t1] = [0, -1];
    let [h2, t2] = [0, -1];
    let l = 0;
    const maxq = Array(n);
    const minq = Array(n);
    for (let r = 0; r < n; ++r) {
        while (h1 <= t1 && nums[maxq[t1]] < nums[r]) {
            --t1;
        }
        while (h2 <= t2 && nums[minq[t2]] > nums[r]) {
            --t2;
        }
        maxq[++t1] = r;
        minq[++t2] = r;
        if (nums[maxq[h1]] - nums[minq[h2]] > limit) {
            ++l;
            if (maxq[h1] < l) {
                ++h1;
            }
            if (minq[h2] < l) {
                ++h2;
            }
        }
    }
    return n - l;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1400-1499/1438.Longest%20Continuous%20Subarray%20With%20Absolute%20Diff%20Less%20Than%20or%20Equal%20to%20Limit/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
