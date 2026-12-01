# 719. 找出第 K 小的数对距离

双指针 · 困难　|　[力扣原题](https://leetcode.cn/problems/find-k-th-smallest-pair-distance/)　|　[返回本类目录](../README.md)

## 题目

<p>数对 <code>(a,b)</code> 由整数 <code>a</code> 和 <code>b</code> 组成，其数对距离定义为 <code>a</code> 和 <code>b</code> 的绝对差值。</p>

<p>给你一个整数数组 <code>nums</code> 和一个整数 <code>k</code> ，数对由 <code>nums[i]</code> 和 <code>nums[j]</code> 组成且满足 <code>0 &lt;= i &lt; j &lt; nums.length</code> 。返回 <strong>所有数对距离中</strong> 第 <code>k</code> 小的数对距离。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,3,1], k = 1
<strong>输出：</strong>0
<strong>解释：</strong>数对和对应的距离如下：
(1,3) -&gt; 2
(1,1) -&gt; 0
(3,1) -&gt; 2
距离第 1 小的数对是 (1,1) ，距离为 0 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,1,1], k = 2
<strong>输出：</strong>0
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>nums = [1,6,1], k = 3
<strong>输出：</strong>5
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == nums.length</code></li>
    <li><code>2 &lt;= n &lt;= 10<sup>4</sup></code></li>
    <li><code>0 &lt;= nums[i] &lt;= 10<sup>6</sup></code></li>
    <li><code>1 &lt;= k &lt;= n * (n - 1) / 2</code></li>
</ul>

## 解题思路

**排序 + 二分查找**

数对距离的第 $k$ 小。 $n\le 10^4$，枚举全部 $O(n^2)$ 对再排序超出限制。距离取值在 $[0, \max-\min]$，具有单调性：不大于 $d$ 的对数随 $d$ 增大而不减。

因此可以对距离二分，判定「有多少对数对距离 $\le d$」。数组排序后，对每个右端点 $b$，左端最小合法值是 $b-d$，用二分找到下界即可在 $O(n \log n)$ 内数完。

在 $[0, \textit{nums}[-1]-\textit{nums}[0]]$ 上二分最小的 $d$ 使得计数 $\ge k$，即为第 $k$ 小距离。

## 解题过程

先对 $\textit{nums}$ 数组进行排序，然后在 $[0, \textit{nums}[n-1]-\textit{nums}[0]]$ 范围内二分枚举数对距离 $\textit{dist}$，若 $\textit{nums}$ 中数对距离小于等于 $\textit{dist}$ 的数量 $\textit{cnt}$ 大于等于 $k$，则尝试缩小 $\textit{dist}$，否则尝试扩大 $\textit{dist}$。

时间复杂度 $O(n \log n \log m)$。其中 $n$ 表示 $\textit{nums}$ 的长度， $m$ 表示 $\textit{nums}$ 中两个数的最大差值。

## TypeScript 答案

```ts
function smallestDistancePair(nums: number[], k: number): number {
    nums.sort((a, b) => a - b);
    const n = nums.length;
    let left = 0,
        right = nums[n - 1] - nums[0];
    while (left < right) {
        let mid = (left + right) >> 1;
        let count = 0,
            i = 0;
        for (let j = 0; j < n; j++) {
            while (nums[j] - nums[i] > mid) {
                i++;
            }
            count += j - i;
        }
        if (count >= k) {
            right = mid;
        } else {
            left = mid + 1;
        }
    }
    return left;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0700-0799/0719.Find%20K-th%20Smallest%20Pair%20Distance/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
