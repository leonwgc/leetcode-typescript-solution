# 31. 下一个排列

数组 · 中等　|　[力扣原题](https://leetcode.cn/problems/next-permutation/)　|　[返回本类目录](../README.md)

## 题目

<p>整数数组的一个 <strong>排列</strong>&nbsp; 就是将其所有成员以序列或线性顺序排列。</p>

<ul>
    <li>例如，<code>arr = [1, 2, 3]</code> ，以下这些都可以视作 <code>arr</code> 的排列：<code>[1, 2, 3], [1, 3, 2], [2, 1, 3], [2, 3, 1], [3, 1, 2], [3, 2, 1]</code> 。</li>
</ul>

<p>整数数组的 <strong>下一个排列</strong> 是指其整数的下一个字典序更大的排列。更正式地，如果数组的所有排列根据其字典顺序从小到大排列在一个容器中，那么数组的 <strong>下一个排列</strong> 就是在这个有序容器中排在它后面的那个排列。如果不存在下一个更大的排列，那么这个数组必须重排为字典序最小的排列（即，其元素按升序排列）。</p>

<ul>
    <li><code>arr = [1, 2, 3]</code> 的下一个排列是 <code>[1, 3, 2]</code> 。</li>
    <li><code>arr = [2, 3, 1]</code> 的下一个排列是 <code>[3, 1, 2]</code> 。</li>
    <li><code>arr = [3, 2, 1]</code> 的下一个排列是 <code>[1, 2, 3]</code> ，因为 <code>[3, 2, 1]</code> 不存在一个字典序更大的排列。</li>
</ul>

<p>给你一个整数数组 <code>nums</code> ，找出 <code>nums</code> 的下一个排列。</p>

<p>必须<strong><a href="https://baike.baidu.com/item/%E5%8E%9F%E5%9C%B0%E7%AE%97%E6%B3%95" target="_blank"> 原地 </a></strong>修改，只允许使用额外常数空间。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,3]
<strong>输出：</strong>[1,3,2]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [3,2,1]
<strong>输出：</strong>[1,2,3]
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,1,5]
<strong>输出：</strong>[1,5,1]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 100</code></li>
    <li><code>0 &lt;= nums[i] &lt;= 100</code></li>
</ul>

## 解题思路

**两次遍历**

若生成全部排列再取当前序列的后继，时间复杂度为 $O(n!)$。 $n \le 100$，无法通过，且题目要求原地修改、仅使用常数额外空间。

我们并不需要全集，只需字典序中紧邻的下一个。下一个排列必须严格大于当前序列，且改动应尽量靠右、幅度尽量小。

注意到，最长降序后缀已经是该段能排出的最大形态；它左侧的 $\textit{nums}[i]$ 才是需要抬高的枢轴。后缀里刚好比 $\textit{nums}[i]$ 大的数位于最右侧，交换后再将后缀翻成升序，改动便落在最右边。若整段均为降序，则不存在更大的排列，反转即回到最小排列。

## 解题过程

我们先从后往前遍历数组 $\textit{nums}$，找到第一个满足 $\textit{nums}[i] \lt \textit{nums}[i + 1]$ 的位置 $i$，那么 $\textit{nums}[i]$ 就是我们需要交换的元素，而 $\textit{nums}[i + 1]$ 到 $\textit{nums}[n - 1]$ 的元素是一个降序序列。

接下来，我们再从后往前遍历数组 $\textit{nums}$，找到第一个满足 $\textit{nums}[j] \gt \textit{nums}[i]$ 的位置 $j$，然后我们交换 $\textit{nums}[i]$ 和 $\textit{nums}[j]$。最后，我们将 $\textit{nums}[i + 1]$ 到 $\textit{nums}[n - 1]$ 的元素反转，即可得到下一个排列。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为数组的长度。

## TypeScript 答案

```ts
function nextPermutation(nums: number[]): void {
    const n = nums.length;
    let i = n - 2;
    while (i >= 0 && nums[i] >= nums[i + 1]) {
        --i;
    }
    if (i >= 0) {
        for (let j = n - 1; j > i; --j) {
            if (nums[j] > nums[i]) {
                [nums[i], nums[j]] = [nums[j], nums[i]];
                break;
            }
        }
    }
    for (let j = n - 1; j > i; --j, ++i) {
        [nums[i + 1], nums[j]] = [nums[j], nums[i + 1]];
    }
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0031.Next%20Permutation/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
