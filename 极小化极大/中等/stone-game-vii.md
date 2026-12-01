# 1690. 石子游戏 VII

极小化极大 · 中等　|　[力扣原题](https://leetcode.cn/problems/stone-game-vii/)　|　[返回本类目录](../README.md)

## 题目

<p>石子游戏中，爱丽丝和鲍勃轮流进行自己的回合，<strong>爱丽丝先开始</strong> 。</p>

<p>有 <code>n</code> 块石子排成一排。每个玩家的回合中，可以从行中 <strong>移除</strong> 最左边的石头或最右边的石头，并获得与该行中剩余石头值之 <strong>和</strong> 相等的得分。当没有石头可移除时，得分较高者获胜。</p>

<p>鲍勃发现他总是输掉游戏（可怜的鲍勃，他总是输），所以他决定尽力 <strong>减小得分的差值</strong> 。爱丽丝的目标是最大限度地 <strong>扩大得分的差值</strong> 。</p>

<p>给你一个整数数组 <code>stones</code> ，其中 <code>stones[i]</code> 表示 <strong>从左边开始</strong> 的第 <code>i</code> 个石头的值，如果爱丽丝和鲍勃都 <strong>发挥出最佳水平</strong> ，请返回他们 <strong>得分的差值</strong> 。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>stones = [5,3,1,4,2]
<strong>输出：</strong>6
<strong>解释：</strong>
- 爱丽丝移除 2 ，得分 5 + 3 + 1 + 4 = 13 。游戏情况：爱丽丝 = 13 ，鲍勃 = 0 ，石子 = [5,3,1,4] 。
- 鲍勃移除 5 ，得分 3 + 1 + 4 = 8 。游戏情况：爱丽丝 = 13 ，鲍勃 = 8 ，石子 = [3,1,4] 。
- 爱丽丝移除 3 ，得分 1 + 4 = 5 。游戏情况：爱丽丝 = 18 ，鲍勃 = 8 ，石子 = [1,4] 。
- 鲍勃移除 1 ，得分 4 。游戏情况：爱丽丝 = 18 ，鲍勃 = 12 ，石子 = [4] 。
- 爱丽丝移除 4 ，得分 0 。游戏情况：爱丽丝 = 18 ，鲍勃 = 12 ，石子 = [] 。
得分的差值 18 - 12 = 6 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>stones = [7,90,5,1,100,10,10,2]
<strong>输出：</strong>122</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == stones.length</code></li>
    <li><code>2 <= n <= 1000</code></li>
    <li><code>1 <= stones[i] <= 1000</code></li>
</ul>

## 解题思路

**记忆化搜索**

每次取走两端之一，得分为剩余石子和，求先手减后手的最大差值。区间博弈可用记忆化： $\textit{dfs}(i,j)$ 表示当前先手相对优势。

前缀和 $s$ 给出去掉左端或右端后的得分，转移取 $s[j+1]-s[i+1]-\textit{dfs}(i+1,j)$ 与 $s[j]-s[i]-\textit{dfs}(i,j-1)$ 的较大者。

## 解题过程

我们先预处理出前缀和数组 $s$，其中 $s[i]$ 表示前 $i$ 个石头的总和。

接下来，设计一个函数 $\textit{dfs}(i, j)$，表示当剩下的石子为 $\textit{stones}[i], \textit{stones}[i + 1], \dots, \textit{stones}[j]$ 时，先手与后手的得分差值。那么答案即为 $\textit{dfs}(0, n - 1)$。

函数 $\textit{dfs}(i, j)$ 的计算过程如下：

- 如果 $i \gt j$，说明当前没有石子，返回 $0$；
- 否则，先手有两种选择，分别是移除 $\textit{stones}[i]$ 或 $\textit{stones}[j]$，然后计算得分差值，即 $a = s[j + 1] - s[i + 1] - \textit{dfs}(i + 1, j)$ 和 $b = s[j] - s[i] - \textit{dfs}(i, j - 1)$，我们取两者中的较大值作为 $\textit{dfs}(i, j)$ 的返回值。

过程中，我们使用记忆化搜索，即使用数组 $f$ 记录函数 $\textit{dfs}(i, j)$ 的返回值，避免重复计算。

时间复杂度 $O(n^2)$，空间复杂度 $O(n^2)$。其中 $n$ 为石子的数量。

## TypeScript 答案

```ts
function stoneGameVII(stones: number[]): number {
    const n = stones.length;
    const s: number[] = Array(n + 1).fill(0);
    for (let i = 0; i < n; ++i) {
        s[i + 1] = s[i] + stones[i];
    }
    const f: number[][] = Array.from({ length: n }, () => Array(n).fill(0));
    const dfs = (i: number, j: number): number => {
        if (i > j) {
            return 0;
        }
        if (f[i][j]) {
            return f[i][j];
        }
        const a = s[j + 1] - s[i + 1] - dfs(i + 1, j);
        const b = s[j] - s[i] - dfs(i, j - 1);
        return (f[i][j] = Math.max(a, b));
    };
    return dfs(0, n - 1);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1600-1699/1690.Stone%20Game%20VII/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
