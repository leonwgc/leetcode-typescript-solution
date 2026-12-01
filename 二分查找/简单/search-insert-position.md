# 35. 搜索插入位置

二分查找 · 简单　|　[力扣原题](https://leetcode.cn/problems/search-insert-position/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个排序数组和一个目标值，在数组中找到目标值，并返回其索引。如果目标值不存在于数组中，返回它将会被按顺序插入的位置。</p>

<p>请必须使用时间复杂度为 <code>O(log n)</code> 的算法。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<pre>
<strong>输入:</strong> nums = [1,3,5,6], target = 5
<strong>输出:</strong> 2
</pre>

<p><strong>示例&nbsp;2:</strong></p>

<pre>
<strong>输入:</strong> nums = [1,3,5,6], target = 2
<strong>输出:</strong> 1
</pre>

<p><strong>示例 3:</strong></p>

<pre>
<strong>输入:</strong> nums = [1,3,5,6], target = 7
<strong>输出:</strong> 4
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>4</sup></code></li>
    <li><code>-10<sup>4</sup> &lt;= nums[i] &lt;= 10<sup>4</sup></code></li>
    <li><code>nums</code> 为&nbsp;<strong>无重复元素&nbsp;</strong>的&nbsp;<strong>升序&nbsp;</strong>排列数组</li>
    <li><code>-10<sup>4</sup> &lt;= target &lt;= 10<sup>4</sup></code></li>
</ul>

## 解题思路

**二分查找**

从左扫描到第一个不小于 $\textit{target}$ 的位置，时间复杂度为 $O(n)$。在 $n \le 10^4$ 的数据范围下可以接受，但数组已升序且无重复，线性遍历没有利用有序性。

插入位置恰好是第一个不小于 $\textit{target}$ 的下标，即有序数组上的下界。为此维护半开区间 $[l, r)$：若 $\textit{nums}[\textit{mid}] \ge \textit{target}$，则答案位于左半（含 $\textit{mid}$）；否则位于 $\textit{mid}$ 右侧。收缩至 $l = r$ 时， $l$ 即为插入点。

## 解题过程

由于 $\textit{nums}$ 数组已经有序，因此我们可以使用二分查找的方法找到目标值 $\textit{target}$ 的插入位置。

时间复杂度 $O(\log n)$，空间复杂度 $O(1)$。其中 $n$ 为数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function searchInsert(nums: number[], target: number): number {
    let [l, r] = [0, nums.length];
    while (l < r) {
        const mid = (l + r) >> 1;
        if (nums[mid] >= target) {
            r = mid;
        } else {
            l = mid + 1;
        }
    }
    return l;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0035.Search%20Insert%20Position/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
