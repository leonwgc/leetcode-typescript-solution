# 1575. 统计所有可行路径

记忆化 · 困难　|　[力扣原题](https://leetcode.cn/problems/count-all-possible-routes/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个 <strong>互不相同</strong>&nbsp;的整数数组，其中&nbsp;<code>locations[i]</code>&nbsp;表示第&nbsp;<code>i</code>&nbsp;个城市的位置。同时给你&nbsp;<code>start</code>，<code>finish</code>&nbsp;和&nbsp;<code>fuel</code>&nbsp;分别表示出发城市、目的地城市和你初始拥有的汽油总量</p>

<p>每一步中，如果你在城市 <code>i</code>&nbsp;，你可以选择任意一个城市 <code>j</code>&nbsp;，满足 &nbsp;<code>j != i</code>&nbsp;且&nbsp;<code>0 &lt;= j &lt; locations.length</code>&nbsp;，并移动到城市&nbsp;<code>j</code>&nbsp;。从城市&nbsp;<code>i</code>&nbsp;移动到&nbsp;<code>j</code>&nbsp;消耗的汽油量为&nbsp;<code>|locations[i] - locations[j]|</code>，<code>|x|</code>&nbsp;表示&nbsp;<code>x</code>&nbsp;的绝对值。</p>

<p>请注意，&nbsp;<code>fuel</code>&nbsp;任何时刻都&nbsp;<strong>不能</strong>&nbsp;为负，且你&nbsp;<strong>可以</strong>&nbsp;经过任意城市超过一次（包括&nbsp;<code>start</code>&nbsp;和&nbsp;<code>finish</code>&nbsp;）。</p>

<p>请你返回从<em>&nbsp;</em><code>start</code>&nbsp;到&nbsp;<code>finish</code>&nbsp;所有可能路径的数目。</p>

<p>由于答案可能很大， 请将它对&nbsp;<code>10^9 + 7</code>&nbsp;取余后返回。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>locations = [2,3,6,8,4], start = 1, finish = 3, fuel = 5
<strong>输出：</strong>4
<strong>解释：</strong>以下为所有可能路径，每一条都用了 5 单位的汽油：
1 -&gt; 3
1 -&gt; 2 -&gt; 3
1 -&gt; 4 -&gt; 3
1 -&gt; 4 -&gt; 2 -&gt; 3
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>locations = [4,3,1], start = 1, finish = 0, fuel = 6
<strong>输出：</strong>5
<strong>解释：</strong>以下为所有可能的路径：
1 -&gt; 0，使用汽油量为 fuel = 1
1 -&gt; 2 -&gt; 0，使用汽油量为 fuel = 5
1 -&gt; 2 -&gt; 1 -&gt; 0，使用汽油量为 fuel = 5
1 -&gt; 0 -&gt; 1 -&gt; 0，使用汽油量为 fuel = 3
1 -&gt; 0 -&gt; 1 -&gt; 0 -&gt; 1 -&gt; 0，使用汽油量为 fuel = 5
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>locations = [5,2,1], start = 0, finish = 2, fuel = 3
<strong>输出：</strong>0
<strong>解释：</strong>没有办法只用 3 单位的汽油从 0 到达 2 。因为最短路径需要 4 单位的汽油。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= locations.length &lt;= 100</code></li>
    <li><code>1 &lt;= locations[i] &lt;= 10<sup>9</sup></code></li>
    <li>所有&nbsp;<code>locations</code>&nbsp;中的整数 <strong>互不相同</strong>&nbsp;。</li>
    <li><code>0 &lt;= start, finish &lt;&nbsp;locations.length</code></li>
    <li><code>1 &lt;= fuel &lt;= 200</code></li>
</ul>

## 解题思路

**记忆化搜索**

从 $\textit{start}$ 出发、油量不超过 $\textit{fuel}$，统计到达 $\textit{finish}$ 的路径数，中途可停留。城市数与油量都不大，但路径可反复经过同一城，不能按简单路径枚举。

状态只需当前城市 $i$ 与剩余油量 $k$。若 $k$ 已不够直达终点则无解；否则当前若已在终点先计入一条「到此为止」的路径，再枚举下一城 $j$ 并递归 $k-|\textit{locations}[i]-\textit{locations}[j]|$。记忆化后状态数为 $O(n \textit{fuel})$。

## 解题过程

我们设计一个函数 $\textit{dfs}(i, k)$，表示从城市 $i$ 出发，剩余汽油量为 $k$ 时，到达目的地 $\textit{finish}$ 的路径数。那么答案就是 $\textit{dfs}(\textit{start}, \textit{fuel})$。

函数 $\textit{dfs}(i, k)$ 的计算过程如下：

- 如果 $k \lt |\textit{locations}[i] - \textit{locations}[\textit{finish}]|$，那么返回 $0$。
- 如果 $i = \textit{finish}$，那么答案路径数初始时为 $1$，否则为 $0$。
- 然后，我们遍历所有城市 $j$，如果 $j \ne i$，那么我们可以从城市 $i$ 移动到城市 $j$，此时剩余汽油量为 $k - |\textit{locations}[i] - \textit{locations}[j]|$，那么我们可以将答案路径数加上 $\textit{dfs}(j, k - |\textit{locations}[i] - \textit{locations}[j]|)$。
- 最后，我们返回答案路径数。

为了避免重复计算，我们可以使用记忆化搜索。

时间复杂度 $O(n^2m)$，空间复杂度 $O(nm)$。其中 $n$ 和 $m$ 分别是数组 $\textit{locations}$ 和 $\textit{fuel}$ 的大小。

## TypeScript 答案

```ts
function countRoutes(locations: number[], start: number, finish: number, fuel: number): number {
    const n = locations.length;
    const f = Array.from({ length: n }, () => Array(fuel + 1).fill(-1));
    const mod = 1e9 + 7;
    const dfs = (i: number, k: number): number => {
        if (k < Math.abs(locations[i] - locations[finish])) {
            return 0;
        }
        if (f[i][k] !== -1) {
            return f[i][k];
        }
        let ans = i === finish ? 1 : 0;
        for (let j = 0; j < n; ++j) {
            if (j !== i) {
                const x = Math.abs(locations[i] - locations[j]);
                ans = (ans + dfs(j, k - x)) % mod;
            }
        }
        return (f[i][k] = ans);
    };
    return dfs(start, fuel);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1500-1599/1575.Count%20All%20Possible%20Routes/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
