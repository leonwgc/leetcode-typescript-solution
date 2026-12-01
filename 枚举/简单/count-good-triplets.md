# 1534. 统计好三元组

枚举 · 简单　|　[力扣原题](https://leetcode.cn/problems/count-good-triplets/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>arr</code> ，以及 <code>a</code>、<code>b</code> 、<code>c</code> 三个整数。请你统计其中好三元组的数量。</p>

<p>如果三元组 <code>(arr[i], arr[j], arr[k])</code> 满足下列全部条件，则认为它是一个 <strong>好三元组</strong> 。</p>

<ul>
    <li><code>0 &lt;= i &lt; j &lt; k &lt;&nbsp;arr.length</code></li>
    <li><code>|arr[i] - arr[j]| &lt;= a</code></li>
    <li><code>|arr[j] - arr[k]| &lt;= b</code></li>
    <li><code>|arr[i] - arr[k]| &lt;= c</code></li>
</ul>

<p>其中 <code>|x|</code> 表示 <code>x</code> 的绝对值。</p>

<p>返回 <strong>好三元组的数量</strong> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>arr = [3,0,1,1,9,7], a = 7, b = 2, c = 3
<strong>输出：</strong>4
<strong>解释：</strong>一共有 4 个好三元组：[(3,0,1), (3,0,1), (3,1,1), (0,1,1)] 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>arr = [1,1,2,2,3], a = 0, b = 0, c = 1
<strong>输出：</strong>0
<strong>解释：</strong>不存在满足所有条件的三元组。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>3 &lt;= arr.length &lt;= 100</code></li>
    <li><code>0 &lt;= arr[i] &lt;= 1000</code></li>
    <li><code>0 &lt;= a, b, c &lt;= 1000</code></li>
</ul>

## 解题思路

**枚举**

统计满足三组绝对值约束的下标三元组。 $n\le 100$，三重循环约 $10^6$ 次比较，足以通过。

按 $i<j<k$ 枚举即可直接套用三个不等式，不必预处理。约束彼此独立，没有值得再换数据结构的单调性。

## 解题过程

我们可以枚举所有的 $i$, $j$ 和 $k$，其中 $i \lt j \lt k$，判断是否同时满足 $|\textit{arr}[i] - \textit{arr}[j]| \le a$， $|\textit{arr}[j] - \textit{arr}[k]| \le b$ 和 $|\textit{arr}[i] - \textit{arr}[k]| \le c$，如果满足则将答案加一。

枚举结束后，即可得到答案。

时间复杂度 $O(n^3)$，空间复杂度 $O(1)$。其中 $n$ 为数组 $\textit{arr}$ 的长度。

## TypeScript 答案

```ts
function countGoodTriplets(arr: number[], a: number, b: number, c: number): number {
    let n = arr.length;
    let ans = 0;
    for (let i = 0; i < n; ++i) {
        for (let j = i + 1; j < n; ++j) {
            for (let k = j + 1; k < n; ++k) {
                if (
                    Math.abs(arr[i] - arr[j]) <= a &&
                    Math.abs(arr[j] - arr[k]) <= b &&
                    Math.abs(arr[i] - arr[k]) <= c
                ) {
                    ++ans;
                }
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1500-1599/1534.Count%20Good%20Triplets/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
