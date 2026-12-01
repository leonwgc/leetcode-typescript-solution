# 1176. 健身计划评估

滑动窗口 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/diet-plan-performance/)　|　[返回本类目录](../README.md)

## 题目

<p>一个节食者在第 <code>i</code> 天消耗 <code>calories[i]</code> 卡路里。</p>

<p>给定一个整数 <code>k</code>，对于&nbsp;<strong>每个</strong>&nbsp;连续的&nbsp;<code>k</code> 天序列（对于所有的&nbsp;<code>0 &lt;= i &lt;= n-k</code>，有&nbsp;<code>calories[i], calories[i+1], ..., calories[i+k-1]</code>），他们想要知道&nbsp;<em>T</em>，即在这 <code>k</code> 天序列期间消耗的总卡路里（<code>calories[i] + calories[i+1] + ... + calories[i+k-1]</code>）：</p>

<ul>
    <li>如果&nbsp;<code>T &lt; lower</code>，那么这份计划相对糟糕，并失去 1 分；&nbsp;</li>
    <li>如果 <code>T &gt; upper</code>，那么这份计划相对优秀，并获得 1 分；</li>
    <li>否则，这份计划普普通通，分值不做变动。</li>
</ul>

<p>请返回统计完所有&nbsp;<code>calories.length</code>&nbsp;天后得到的总分作为评估结果。</p>

<p>注意：总分可能是负数。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>calories = [1,2,3,4,5], k = 1, lower = 3, upper = 3
<strong>输出：</strong>0
<strong>解释：</strong>calories[0], calories[1] &lt; lower 而 calories[3], calories[4] &gt; upper, 总分 = 0.</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>calories = [3,2], k = 2, lower = 0, upper = 1
<strong>输出：</strong>1
<strong>解释：</strong>calories[0] + calories[1] &gt; upper, 总分 = 1.
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>calories = [6,5,0,0], k = 2, lower = 1, upper = 5
<strong>输出：</strong>0
<strong>解释：</strong>calories[0] + calories[1] &gt; upper, calories[2] + calories[3] &lt; lower, 总分 = 0.
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= k &lt;= calories.length &lt;= 10^5</code></li>
    <li><code>0 &lt;= calories[i] &lt;= 20000</code></li>
    <li><code>0 &lt;= lower &lt;= upper</code></li>
</ul>

## 解题思路

**滑动窗口**

方法一额外使用 $O(n)$ 前缀数组。定长窗口只需维护当前和：右端加入、左端减去，空间降为常数，判定规则不变。

## 解题过程

我们维护一个长度为 $k$ 的滑动窗口，窗口内元素之和记为 $s$。如果 $s \lt \textit{lower}$，则分数减 $1$；如果 $s \gt \textit{upper}$，则分数加 $1$。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为数组 $\textit{calories}$ 的长度。

## TypeScript 答案

```ts
function dietPlanPerformance(calories: number[], k: number, lower: number, upper: number): number {
    const n = calories.length;
    let s = calories.slice(0, k).reduce((a, b) => a + b);
    let ans = 0;
    if (s < lower) {
        --ans;
    } else if (s > upper) {
        ++ans;
    }
    for (let i = k; i < n; ++i) {
        s += calories[i] - calories[i - k];
        if (s < lower) {
            --ans;
        } else if (s > upper) {
            ++ans;
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1100-1199/1176.Diet%20Plan%20Performance/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
