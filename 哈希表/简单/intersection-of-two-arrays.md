# 349. 两个数组的交集

哈希表 · 简单　|　[力扣原题](https://leetcode.cn/problems/intersection-of-two-arrays/)　|　[返回本类目录](../README.md)

## 题目

<p>给定两个数组&nbsp;<code>nums1</code>&nbsp;和&nbsp;<code>nums2</code> ，返回 <em>它们的 <span data-keyword="array-intersection">交集</span></em>&nbsp;。输出结果中的每个元素一定是 <strong>唯一</strong> 的。我们可以 <strong>不考虑输出结果的顺序</strong> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums1 = [1,2,2,1], nums2 = [2,2]
<strong>输出：</strong>[2]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums1 = [4,9,5], nums2 = [9,4,9,8,4]
<strong>输出：</strong>[9,4]
<strong>解释：</strong>[4,9] 也是可通过的
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums1.length, nums2.length &lt;= 1000</code></li>
    <li><code>0 &lt;= nums1[i], nums2[i] &lt;= 1000</code></li>
</ul>

## 解题思路

**哈希表或数组**

两数组的去重交集。双重循环配对数为 $O(nm)$。值域或哈希可 $O(1)$ 查询。

把一边放入集合，扫另一边并在命中后删除以免重复。代码直接求两集合之交。

## 解题过程

我们先用哈希表或者一个长度为 $1001$ 的数组 $s$ 记录数组 $\textit{nums1}$ 中出现的元素，然后遍历数组 $\textit{nums2}$ 中每个元素，如果元素 $x$ 在 $s$ 中，那么将 $x$ 加入答案，并且从 $s$ 中移除 $x$。

遍历结束后，返回答案数组即可。

时间复杂度 $O(n+m)$，空间复杂度 $O(n)$。其中 $n$ 和 $m$ 分别是数组 $\textit{nums1}$ 和 $\textit{nums2}$ 的长度。

## TypeScript 答案

```ts
function intersection(nums1: number[], nums2: number[]): number[] {
    const s = new Set(nums1);
    return [...new Set(nums2.filter(x => s.has(x)))];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0349.Intersection%20of%20Two%20Arrays/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
