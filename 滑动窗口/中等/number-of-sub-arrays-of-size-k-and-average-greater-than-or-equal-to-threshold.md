# 1343. 大小为 K 且平均值大于等于阈值的子数组数目

滑动窗口 · 中等　|　[力扣原题](https://leetcode.cn/problems/number-of-sub-arrays-of-size-k-and-average-greater-than-or-equal-to-threshold/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组&nbsp;<code>arr</code>&nbsp;和两个整数 <code>k</code>&nbsp;和 <code>threshold</code>&nbsp;。</p>

<p>请你返回长度为 <code>k</code>&nbsp;且平均值大于等于&nbsp;<code>threshold</code>&nbsp;的子数组数目。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>arr = [2,2,2,2,5,5,5,8], k = 3, threshold = 4
<strong>输出：</strong>3
<strong>解释：</strong>子数组 [2,5,5],[5,5,5] 和 [5,5,8] 的平均值分别为 4，5 和 6 。其他长度为 3 的子数组的平均值都小于 4 （threshold 的值)。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>arr = [11,13,17,23,29,31,7,5,2,3], k = 3, threshold = 5
<strong>输出：</strong>6
<strong>解释：</strong>前 6 个长度为 3 的子数组平均值都大于 5 。注意平均值不是整数。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= arr.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= arr[i] &lt;= 10<sup>4</sup></code></li>
    <li><code>1 &lt;= k &lt;= arr.length</code></li>
    <li><code>0 &lt;= threshold &lt;= 10<sup>4</sup></code></li>
</ul>

## 解题思路

**滑动窗口**

定长 $k$ 的子数组平均数 $\ge \textit{threshold}$。 $n \le 10^5$，不可每次重算窗口。平均数比较等价于窗口和与 $k \times \textit{threshold}$ 比较。维护长为 $k$ 的滑动和，右进左出，线性统计达标窗口。

## 解题过程

不妨将 $\textit{threshold}$ 乘以 $k$，这样我们就可以直接比较窗口内的和与 $\textit{threshold}$ 的大小关系。

我们维护一个长度为 $k$ 的滑动窗口，每次计算窗口内的和 $s$，如果 $s$ 大于等于 $\textit{threshold}$，则答案加一。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为数组 $\textit{arr}$ 的长度。

## TypeScript 答案

```ts
function numOfSubarrays(arr: number[], k: number, threshold: number): number {
    threshold *= k;
    let s = arr.slice(0, k).reduce((acc, cur) => acc + cur, 0);
    let ans = s >= threshold ? 1 : 0;
    for (let i = k; i < arr.length; ++i) {
        s += arr[i] - arr[i - k];
        ans += s >= threshold ? 1 : 0;
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1300-1399/1343.Number%20of%20Sub-arrays%20of%20Size%20K%20and%20Average%20Greater%20than%20or%20Equal%20to%20Threshold/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
