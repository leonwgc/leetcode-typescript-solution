# 1230. 抛掷硬币

概率与统计 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/toss-strange-coins/)　|　[返回本类目录](../README.md)

## 题目

<p>有一些不规则的硬币。在这些硬币中，<code>prob[i]</code>&nbsp;表示第&nbsp;<code>i</code>&nbsp;枚硬币正面朝上的概率。</p>

<p>请对每一枚硬币抛掷&nbsp;<strong>一次</strong>，然后返回正面朝上的硬币数等于&nbsp;<code>target</code>&nbsp;的概率。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>prob = [0.4], target = 1
<strong>输出：</strong>0.40000
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>prob = [0.5,0.5,0.5,0.5,0.5], target = 0
<strong>输出：</strong>0.03125
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= prob.length &lt;= 1000</code></li>
    <li><code>0 &lt;= prob[i] &lt;= 1</code></li>
    <li><code>0 &lt;= target&nbsp;</code><code>&lt;= prob.length</code></li>
    <li>如果答案与标准答案的误差在&nbsp;<code>10^-5</code>&nbsp;内，则被视为正确答案。</li>
</ul>

## 解题思路

**动态规划**

每枚硬币正面概率不同，求恰好 $\textit{target}$ 枚朝上的概率。 $n \le 1000$，枚举子集不可行。前 $i$ 枚中恰有 $j$ 枚朝上的概率只依赖前 $i-1$ 枚：第 $i$ 枚反面则 $j$ 不变，正面则由 $j-1$ 转移。

令 $f[i][j]$ 为该概率，初值 $f[0][0]=1$，按硬币顺序填表，答案为 $f[n][\textit{target}]$。二维表把独立试验的卷积展开成线性递推。

## 解题过程

我们定义 $f[i][j]$ 表示前 $i$ 枚硬币中有 $j$ 枚正面朝上的概率，初始时 $f[0][0]=1$，答案即为 $f[n][\textit{target}]$。

考虑 $f[i][j]$，其中 $i \geq 1$，如果当前硬币反面朝上，那么 $f[i][j] = (1 - p) \times f[i - 1][j]$；如果当前硬币正面朝上，并且 $j \gt 0$，那么 $f[i][j] = p \times f[i - 1][j - 1]$。因此状态转移方程为：

$$
f[i][j] = \begin{cases}
(1 - p) \times f[i - 1][j], & j = 0 \\
(1 - p) \times f[i - 1][j] + p \times f[i - 1][j - 1], & j \gt 0
\end{cases}
$$

其中 $p$ 表示第 $i$ 枚硬币正面朝上的概率。

时间复杂度 $O(n \textit{target})$，空间复杂度 $O(n \textit{target})$。其中 $n$ 为硬币的数量。

## TypeScript 答案

```ts
function probabilityOfHeads(prob: number[], target: number): number {
    const n = prob.length;
    const f = new Array(n + 1).fill(0).map(() => new Array(target + 1).fill(0));
    f[0][0] = 1;
    for (let i = 1; i <= n; ++i) {
        for (let j = 0; j <= target; ++j) {
            f[i][j] = f[i - 1][j] * (1 - prob[i - 1]);
            if (j) {
                f[i][j] += f[i - 1][j - 1] * prob[i - 1];
            }
        }
    }
    return f[n][target];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1230.Toss%20Strange%20Coins/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
