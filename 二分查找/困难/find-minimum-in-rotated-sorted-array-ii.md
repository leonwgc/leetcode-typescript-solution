# 154. 寻找旋转排序数组中的最小值 II

二分查找 · 困难　|　[力扣原题](https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array-ii/)　|　[返回本类目录](../README.md)

## 题目

已知一个长度为 <code>n</code> 的数组，预先按照升序排列，经由 <code>1</code> 到 <code>n</code> 次 <strong>旋转</strong> 后，得到输入数组。例如，原数组 <code>nums = [0, 1, 4, 4, 5, 6, 7]</code> 在变化后可能得到：
<ul>
    <li>若旋转 <code>4</code> 次，则可以得到 <code>[4, 5, 6, 7, 0, 1, 4]</code></li>
    <li>若旋转 <code>7</code> 次，则可以得到 <code>[0, 1, 4, 4, 5, 6, 7]</code></li>
</ul>

<p>注意，数组 <code>[a[0], a[1], a[2], ..., a[n-1]]</code> <strong>旋转一次</strong> 的结果为数组 <code>[a[n-1], a[0], a[1], a[2], ..., a[n-2]]</code> 。</p>

<p>给你一个可能存在 <strong>重复</strong> 元素值的数组 <code>nums</code> ，它原来是一个升序排列的数组，并按上述情形进行了多次旋转。请你找出并返回数组中的 <strong>最小元素</strong> 。</p>

<p>你必须尽可能减少整个过程的操作步骤。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,3,5]
<strong>输出：</strong>1
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [2,2,2,0,1]
<strong>输出：</strong>0
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == nums.length</code></li>
    <li><code>1 &lt;= n &lt;= 5000</code></li>
    <li><code>-5000 &lt;= nums[i] &lt;= 5000</code></li>
    <li><code>nums</code> 原来是一个升序排序的数组，并进行了 <code>1</code> 至 <code>n</code> 次旋转</li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong>这道题与 <a href="https://leetcode.cn/problems/find-minimum-in-rotated-sorted-array/description/">寻找旋转排序数组中的最小值</a> 类似，但 <code>nums</code> 可能包含重复元素。允许重复会影响算法的时间复杂度吗？会如何影响，为什么？</p>

## 解题思路

**二分查找**

与上一题相比允许重复。 $\textit{nums}[\textit{mid}]=\textit{nums}[r]$ 时无法判断最小值在哪一侧，只能把 $r$ 减一缩小范围。最坏全相等时退化为 $O(n)$，这是重复元素带来的代价。其余分支仍按旋转数组的二分收缩。

## 解题过程

我们定义二分查找的左边界 $l = 0$，右边界 $r = n - 1$。每次计算中间位置 $\textit{mid} = (l + r) \gg 1$，比较 $\textit{nums}[\textit{mid}]$ 和 $\textit{nums}[r]$ 的大小关系：

- 如果 $\textit{nums}[\textit{mid}] > \textit{nums}[r]$，说明最小值在 $\textit{mid}$ 的右侧，因此将 $l$ 更新为 $\textit{mid} + 1$。
- 如果 $\textit{nums}[\textit{mid}] = \textit{nums}[r]$，无法确定最小值的位置，但可以将 $r$ 向左移动一位，即 $r = r - 1$，以缩小搜索范围。
- 如果 $\textit{nums}[\textit{mid}] < \textit{nums}[r]$，说明最小值在 $\textit{mid}$ 的左侧或 $\textit{mid}$ 本身，因此将 $r$ 更新为 $\textit{mid}$。

当 $l$ 与 $r$ 相遇时，指针 $l$ 就指向了最小值的位置，返回 $\textit{nums}[l]$ 即可。

时间复杂度 $O(n)$，最坏情况下数组中所有元素都相同，需要遍历整个数组。空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function findMin(nums: number[]): number {
    let l = 0,
        r = nums.length - 1;
    while (l < r) {
        let mid = (l + r) >> 1;
        if (nums[mid] > nums[r]) {
            l = mid + 1;
        } else if (nums[mid] == nums[r]) {
            r--;
        } else {
            r = mid;
        }
    }
    return nums[l];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0154.Find%20Minimum%20in%20Rotated%20Sorted%20Array%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
