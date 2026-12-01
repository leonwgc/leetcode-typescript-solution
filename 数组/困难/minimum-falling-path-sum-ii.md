# 1289. 下降路径最小和  II

数组 · 困难　|　[力扣原题](https://leetcode.cn/problems/minimum-falling-path-sum-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个&nbsp;<code>n x n</code> 整数矩阵&nbsp;<code>grid</code>&nbsp;，请你返回 <strong>非零偏移下降路径</strong> 数字和的最小值。</p>

<p><strong>非零偏移下降路径</strong> 定义为：从&nbsp;<code>grid</code> 数组中的每一行选择一个数字，且按顺序选出来的数字中，相邻数字不在原数组的同一列。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1200-1299/1289.Minimum%20Falling%20Path%20Sum%20II/images/falling-grid.jpg" style="width: 244px; height: 245px;" /></p>

<pre>
<strong>输入：</strong>grid = [[1,2,3],[4,5,6],[7,8,9]]
<strong>输出：</strong>13
<strong>解释：</strong>
所有非零偏移下降路径包括：
[1,5,9], [1,5,7], [1,6,7], [1,6,8],
[2,4,8], [2,4,9], [2,6,7], [2,6,8],
[3,4,8], [3,4,9], [3,5,7], [3,5,9]
下降路径中数字和最小的是&nbsp;[1,5,7] ，所以答案是&nbsp;13 。
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>grid = [[7]]
<strong>输出：</strong>7
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == grid.length == grid[i].length</code></li>
    <li><code>1 &lt;= n &lt;= 200</code></li>
    <li><code>-99 &lt;= grid[i][j] &lt;= 99</code></li>
</ul>

## 解题思路

**动态规划（滚动数组）**

下降路径相邻行不能同列。 $n \le 200$，朴素 $O(n^3)$ 可过。第 $i$ 行选列 $j$ 的最优值是上一行除 $j$ 外的最小路径和加上 $\textit{grid}[i][j]$。

只保留上一行的 $n$ 个值，当前行现场加上「除本列外的最小前缀」。滚动数组去掉行维。

## 解题过程

定义 $f[i][j]$ 表示前 $i$ 行且最后一个数字在第 $j$ 列的最小路径和：

$$
f[i][j] = \min_{k \neq j} f[i - 1][k] + \textit{grid}[i - 1][j]
$$

答案为 $\min_{0 \leq j < n} f[n][j]$。滚动之后只保留最后一行，也就是一维数组 $f$ 的最小值。

$f[i][j]$ 只依赖上一行，因此用两个长度为 $n$ 的一维数组 $f$、 $g$ 滚动即可。

时间复杂度 $O(n^3)$，空间复杂度 $O(n)$。其中 $n$ 为矩阵的行数。

## TypeScript 答案

```ts
function minFallingPathSum(grid: number[][]): number {
    const n = grid.length;
    const f: number[] = Array(n).fill(0);
    for (const row of grid) {
        const g = [...row];
        for (let i = 0; i < n; ++i) {
            let t = Infinity;
            for (let j = 0; j < n; ++j) {
                if (j !== i) {
                    t = Math.min(t, f[j]);
                }
            }
            g[i] += t === Infinity ? 0 : t;
        }
        f.splice(0, n, ...g);
    }
    return Math.min(...f);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1289.Minimum%20Falling%20Path%20Sum%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
