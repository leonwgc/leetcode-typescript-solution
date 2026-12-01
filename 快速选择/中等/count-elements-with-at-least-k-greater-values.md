# 3759. 统计合格元素的数目

快速选择 · 中等　|　[力扣原题](https://leetcode.cn/problems/count-elements-with-at-least-k-greater-values/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个长度为 <code>n</code> 的整数数组 <code>nums</code> 和一个整数 <code>k</code>。</p>

<p>如果数组 <code>nums</code> 中的某个元素满足以下条件，则称其为 <strong>合格元素</strong>：存在&nbsp;<strong>至少</strong> <code>k</code> 个元素&nbsp;<strong>严格大于&nbsp;</strong>它。</p>

<p>返回一个整数，表示数组 <code>nums</code> 中合格元素的总数。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [3,1,2], k = 1</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p>元素 1 和 2 均有至少 <code>k = 1</code> 个元素大于它们。<br />
没有元素比 3 更大。因此答案是 2。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [5,5,5], k = 2</span></p>

<p><strong>输出：</strong> <span class="example-io">0</span></p>

<p><strong>解释：</strong></p>

<p>由于所有元素都等于 5，没有任何元素比其他元素大。因此答案是 0。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n == nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>9</sup></code></li>
    <li><code>0 &lt;= k &lt; n</code></li>
</ul>

## 解题思路

**排序**

合格与否只取决于有多少个严格更大的值。 $k=0$ 时全部合格；否则排序后，下标 $n-k$ 处的值是「第 $k$ 大」的门槛，它左边且严格更小的元素才合格。

## 解题过程

如果 $k = 0$，那么数组中所有元素均为合格元素，直接返回数组长度即可。

否则，我们对数组进行排序，记排序后数组长度为 $n$。对于每个下标 $i$ 满足 $0 \\\textit{leq} i < n - k$ 的元素，如果它严格小于下标为 $n - k$ 的元素，则它是一个合格元素。我们只需统计这样的元素个数并返回即可。

时间复杂度 $O(n \log n)$，空间复杂度 $O(\log n)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function countElements(nums: number[], k: number): number {
    const n = nums.length;
    if (k === 0) {
        return n;
    }
    nums.sort((a, b) => a - b);
    let ans = 0;
    for (let i = 0; i < n - k; ++i) {
        if (nums[n - k] > nums[i]) {
            ++ans;
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3700-3799/3759.Count%20Elements%20With%20at%20Least%20K%20Greater%20Values/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
