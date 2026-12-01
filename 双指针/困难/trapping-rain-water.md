# 42. 接雨水

双指针 · 困难　|　[力扣原题](https://leetcode.cn/problems/trapping-rain-water/)　|　[返回本类目录](../README.md)

## 题目

<p>给定&nbsp;<code>n</code> 个非负整数表示每个宽度为 <code>1</code> 的柱子的高度图，计算按此排列的柱子，下雨之后能接多少雨水。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0000-0099/0042.Trapping%20Rain%20Water/images/rainwatertrap.png" style="height: 161px; width: 412px;" /></p>

<pre>
<strong>输入：</strong>height = [0,1,0,2,1,0,1,3,2,1,2,1]
<strong>输出：</strong>6
<strong>解释：</strong>上面是由数组 [0,1,0,2,1,0,1,3,2,1,2,1] 表示的高度图，在这种情况下，可以接 6 个单位的雨水（蓝色部分表示雨水）。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>height = [4,2,0,3,2,5]
<strong>输出：</strong>9
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == height.length</code></li>
    <li><code>1 &lt;= n &lt;= 2 * 10<sup>4</sup></code></li>
    <li><code>0 &lt;= height[i] &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**动态规划**

位置 $i$ 能接的雨水量等于 $\min(\textit{leftMax}, \textit{rightMax}) - \textit{height}[i]$。若对每个 $i$ 都向左右重新扫描最高柱，时间复杂度为 $O(n^2)$。 $n \le 2 \times 10^4$，容易超时。

左侧最高只取决于 $i$ 及其左边，右侧最高只取决于 $i$ 及其右边，都可以线性预处理。用两个数组分别记录每个位置「含自身」的左侧最高柱与右侧最高柱，再对每个位置取两侧最小值减去自身高度并求和。

## 解题过程

我们定义 $\textit{left}[i]$ 表示下标 $i$ 位置及其左边的最高柱子的高度，定义 $\textit{right}[i]$ 表示下标 $i$ 位置及其右边的最高柱子的高度。那么下标 $i$ 位置能接的雨水量为 $\min(\textit{left}[i], \textit{right}[i]) - \textit{height}[i]$。我们遍历数组，计算出 $\textit{left}[i]$ 和 $\textit{right}[i]$，最后答案为 $\sum_{i=0}^{n-1} \min(\textit{left}[i], \textit{right}[i]) - \textit{height}[i]$。

时间复杂度 $O(n)$，空间复杂度 $O(n)$。其中 $n$ 为数组的长度。

## TypeScript 答案

```ts
function trap(height: number[]): number {
    const n = height.length;
    const left: number[] = new Array(n).fill(height[0]);
    const right: number[] = new Array(n).fill(height[n - 1]);
    for (let i = 1; i < n; ++i) {
        left[i] = Math.max(left[i - 1], height[i]);
        right[n - i - 1] = Math.max(right[n - i], height[n - i - 1]);
    }
    let ans = 0;
    for (let i = 0; i < n; ++i) {
        ans += Math.min(left[i], right[i]) - height[i];
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0042.Trapping%20Rain%20Water/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
