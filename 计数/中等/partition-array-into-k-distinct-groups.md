# 3659. 数组元素分组

计数 · 中等　|　[力扣原题](https://leetcode.cn/problems/partition-array-into-k-distinct-groups/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 和一个整数 <code>k</code>。</p>

<p>请你判断是否可以将 <code>nums</code> 中的所有元素分成一个或多个组，使得：</p>

<ul>
    <li>每个组&nbsp;<strong>恰好&nbsp;</strong>包含 <code>k</code> 个元素。</li>
    <li>每组中的元素&nbsp;<strong>互不相同</strong>。</li>
    <li><code>nums</code> 中的每个元素&nbsp;<strong>必须&nbsp;</strong>被分配到&nbsp;<strong>恰好一个&nbsp;</strong>组中。</li>
</ul>

<p>如果可以完成这样的分组，返回 <code>true</code>；否则，返回 <code>false</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,2,3,4], k = 2</span></p>

<p><strong>输出：</strong> <span class="example-io">true</span></p>

<p><strong>解释：</strong></p>

<p>一种可能的分组方式是分成 2 组：</p>

<ul>
    <li>组 1：<code>[1, 2]</code></li>
    <li>组 2：<code>[3, 4]</code></li>
</ul>

<p>每个组包含 <code>k = 2</code> 个不同的元素，并且所有元素都被恰好使用一次。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [3,5,2,2], k = 2</span></p>

<p><strong>输出：</strong> <span class="example-io">true</span></p>

<p><strong>解释：</strong></p>

<p>一种可能的分组方式是分成 2 组：</p>

<ul>
    <li>组 1：<code>[2, 3]</code></li>
    <li>组 2：<code>[2, 5]</code></li>
</ul>

<p>每个组包含 <code>k = 2</code> 个不同的元素，并且所有元素都被恰好使用一次。</p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,5,2,3], k = 3</span></p>

<p><strong>输出：</strong> <span class="example-io">false</span></p>

<p><strong>解释：</strong></p>

<p>无法用所有值恰好一次性组成含有 <code>k = 3</code> 个不同元素的组。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= k &lt;= nums.length</code></li>
</ul>

## 解题思路

**计数**

要分成若干组，每组恰好 $k$ 个不同元素。 $n$ 若不能被 $k$ 整除则组数不是整数，直接失败。

组数为 $m=n/k$。同一值不能在一组出现两次，故任一值的次数不能超过 $m$，否则无法分到不同组。

该上界也充分：次数都不超过 $m$ 时，可轮转分配到 $m$ 组。计数后取最大频次与 $m$ 比较。

## 解题过程

我们记数组的长度为 $n$。如果 $n$ 不能被 $k$ 整除，那么无法将数组分成若干个每组包含 $k$ 个元素的组，直接返回 $\textit{false}$。

接下来，我们计算每组的大小 $m = n / k$，并统计数组中每个元素的出现次数。如果某个元素的出现次数超过了 $m$，那么也无法将其分到任何一组中，直接返回 $\textit{false}$。

最后，如果所有元素的出现次数都不超过 $m$，那么就可以将数组分成若干个每组包含 $k$ 个元素的组，返回 $\textit{true}$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$ 或 $O(M)$。其中 $n$ 是数组的长度，而 $M$ 是数组中元素的最大值。

## TypeScript 答案

```ts
function partitionArray(nums: number[], k: number): boolean {
    const n = nums.length;
    if (n % k) {
        return false;
    }
    const m = n / k;
    const mx = Math.max(...nums);
    const cnt: number[] = Array(mx + 1).fill(0);
    for (const x of nums) {
        if (++cnt[x] > m) {
            return false;
        }
    }
    return true;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3600-3699/3659.Partition%20Array%20Into%20K-Distinct%20Groups/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
