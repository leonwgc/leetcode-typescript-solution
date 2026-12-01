# 877. 石子游戏

动态规划 · 中等　|　[力扣原题](https://leetcode.cn/problems/stone-game/)　|　[返回本类目录](../README.md)

## 题目

<p>Alice 和 Bob 用几堆石子在做游戏。一共有偶数堆石子，<strong>排成一行</strong>；每堆都有 <strong>正</strong> 整数颗石子，数目为 <code>piles[i]</code>&nbsp;。</p>

<p>游戏以谁手中的石子最多来决出胜负。石子的 <strong>总数</strong> 是 <strong>奇数</strong> ，所以没有平局。</p>

<p>Alice 和 Bob 轮流进行，<strong>Alice 先开始</strong> 。 每回合，玩家从行的 <strong>开始</strong> 或 <strong>结束</strong> 处取走整堆石头。 这种情况一直持续到没有更多的石子堆为止，此时手中 <strong>石子最多</strong> 的玩家 <strong>获胜</strong> 。</p>

<p>假设 Alice 和 Bob 都发挥出最佳水平，当 Alice 赢得比赛时返回&nbsp;<code>true</code>&nbsp;，当 Bob 赢得比赛时返回&nbsp;<code>false</code>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>piles = [5,3,4,5]
<strong>输出：</strong>true
<strong>解释：</strong>
Alice 先开始，只能拿前 5 颗或后 5 颗石子 。
假设他取了前 5 颗，这一行就变成了 [3,4,5] 。
如果 Bob 拿走前 3 颗，那么剩下的是 [4,5]，Alice 拿走后 5 颗赢得 10 分。
如果 Bob 拿走后 5 颗，那么剩下的是 [3,4]，Alice 拿走后 4 颗赢得 9 分。
这表明，取前 5 颗石子对 Alice 来说是一个胜利的举动，所以返回 true 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>piles = [3,7,2,3]
<strong>输出：</strong>true
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= piles.length &lt;= 500</code></li>
    <li><code>piles.length</code> 是 <strong>偶数</strong></li>
    <li><code>1 &lt;= piles[i] &lt;= 500</code></li>
    <li><code>sum(piles[i])</code>&nbsp;是 <strong>奇数</strong></li>
</ul>

## 解题思路

**动态规划**

记忆化搜索的区间转移可改成递推，去掉递归。 $f[i][j]$ 表示区间 $[i,j]$ 上当前手的净收益，由长度为 $1$ 的对角线向外填。

转移式与方法一相同。答案看 $f[0][n-1]$ 是否为正。

## 解题过程

我们也可以使用动态规划的方法，定义 $f[i][j]$ 表示当前玩家在 $\textit{piles}[i..j]$ 这部分石子中能够获得的最大石子数的差值。那么最后答案就是 $f[0][n - 1] \gt 0$。

初始时 $f[i][i]=\textit{piles}[i]$，因为只有一堆石子，所以当前玩家只能拿取这堆石子，差值为 $\textit{piles}[i]$。

考虑 $f[i][j]$，其中 $i \lt j$，有两种情况：

- 如果当前玩家拿走了石子堆 $\textit{piles}[i]$，那么剩下的石子堆为 $\textit{piles}[i + 1..j]$，此时轮到另一个玩家进行游戏，所以 $f[i][j] = \textit{piles}[i] - f[i + 1][j]$。
- 如果当前玩家拿走了石子堆 $\textit{piles}[j]$，那么剩下的石子堆为 $\textit{piles}[i..j - 1]$，此时轮到另一个玩家进行游戏，所以 $f[i][j] = \textit{piles}[j] - f[i][j - 1]$。

因此，最终的状态转移方程为 $f[i][j] = \max(\textit{piles}[i] - f[i + 1][j], \textit{piles}[j] - f[i][j - 1])$。

最后，我们只需要判断 $f[0][n - 1] \gt 0$ 即可。

时间复杂度 $O(n^2)$，空间复杂度 $O(n^2)$。其中 $n$ 是石子的堆数。

相似题目：

- [486. 预测赢家](https://github.com/doocs/leetcode/blob/main/solution/0400-0499/0486.Predict%20the%20Winner/README.md)

## TypeScript 答案

```ts
function stoneGame(piles: number[]): boolean {
    const n = piles.length;
    const f: number[][] = new Array(n).fill(0).map(() => new Array(n).fill(0));
    for (let i = 0; i < n; ++i) {
        f[i][i] = piles[i];
    }
    for (let i = n - 2; i >= 0; --i) {
        for (let j = i + 1; j < n; ++j) {
            f[i][j] = Math.max(piles[i] - f[i + 1][j], piles[j] - f[i][j - 1]);
        }
    }
    return f[0][n - 1] > 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0877.Stone%20Game/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
