# 456. 132 模式

单调栈 · 中等　|　[力扣原题](https://leetcode.cn/problems/132-pattern/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> ，数组中共有 <code>n</code> 个整数。<strong>132 模式的子序列</strong> 由三个整数 <code>nums[i]</code>、<code>nums[j]</code> 和 <code>nums[k]</code> 组成，并同时满足：<code>i < j < k</code> 和 <code>nums[i] < nums[k] < nums[j]</code> 。</p>

<p>如果 <code>nums</code> 中存在 <strong>132 模式的子序列</strong> ，返回 <code>true</code> ；否则，返回 <code>false</code> 。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,2,3,4]
<strong>输出：</strong>false
<strong>解释：</strong>序列中不存在 132 模式的子序列。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [3,1,4,2]
<strong>输出：</strong>true
<strong>解释：</strong>序列中有 1 个 132 模式的子序列： [1, 4, 2] 。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = [-1,3,2,0]
<strong>输出：</strong>true
<strong>解释：</strong>序列中有 3 个 132 模式的的子序列：[-1, 3, 2]、[-1, 3, 0] 和 [-1, 2, 0] 。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == nums.length</code></li>
    <li><code>1 <= n <= 2 * 10<sup>5</sup></code></li>
    <li><code>-10<sup>9</sup> <= nums[i] <= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**单调栈**

要找 $i<j<k$ 且 $\textit{nums}[i]<\textit{nums}[k]<\textit{nums}[j]$。枚举三下标是 $O(n^3)$；枚举 $j$ 再左右扫描仍是 $O(n^2)$。

从右向左维护单调递减栈，并用 $vk$ 记录栈中弹出的、小于当前值的最大数，即目前最好的 $\textit{nums}[k]$。当前值若小于 $vk$，它就可以当 $\textit{nums}[i]$。

栈里是候选的 $\textit{nums}[j]$（更大的峰）。先更新 $vk$ 再入栈，保证 $k$ 在 $j$ 右侧。

## 解题过程

我们可以枚举从右往左枚举整数 $\textit{nums}[i]$，并维护一个单调栈，栈中的元素从栈底到栈顶单调递减。维护一个变量 $vk$，表示 $\textit{nums}[i]$ 右侧且小于 $\textit{nums}[i]$ 的最大值。初始时， $vk$ 的值为 $-\infty$。

我们从右往左遍历数组，对于遍历到的每个元素 $\textit{nums}[i]$，如果 $\textit{nums}[i]$ 小于 $vk$，则说明我们找到了一个满足 $\textit{nums}[i] \lt \textit{nums}[k] \lt \textit{nums}[j]$ 的三元组，返回 `true`。否则，如果栈顶元素小于 $\textit{nums}[i]$，则我们循环将栈顶元素出栈，并且更新 $vk$ 的值为出栈元素，直到栈为空或者栈顶元素大于等于 $\textit{nums}[i]$。最后，我们将 $\textit{nums}[i]$ 入栈。

如果遍历结束后仍未找到满足条件的三元组，说明不存在这样的三元组，返回 `false`。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组的长度。

## TypeScript 答案

```ts
function find132pattern(nums: number[]): boolean {
    let vk = -Infinity;
    const stk: number[] = [];
    for (let i = nums.length - 1; i >= 0; --i) {
        if (nums[i] < vk) {
            return true;
        }
        while (stk.length && stk[stk.length - 1] < nums[i]) {
            vk = stk.pop()!;
        }
        stk.push(nums[i]);
    }
    return false;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0456.132%20Pattern/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
