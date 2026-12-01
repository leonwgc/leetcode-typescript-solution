# 486. 预测赢家

极小化极大 · 中等　|　[力扣原题](https://leetcode.cn/problems/predict-the-winner/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code>。</p>

<p>玩家 1 和玩家 2 基于这个数组设计了一个游戏。</p>

<p>玩家 1 和玩家 2 轮流进行自己的回合，玩家 1 先手。开始时，两个玩家的初始分值都是 <code>0</code> 。</p>

<p>每一回合，玩家从数组的 <strong>任意一端</strong> 取一个数字（即，<code>nums[0]</code> 或 <code>nums[nums.length - 1]</code>），取到的数字将会从数组中 <strong>移除</strong>（数组长度减 <code>1</code> ）。玩家选中的数字将会加到他的得分上。当数组中没有剩余数字可取时，游戏结束。</p>

<p>如果玩家 1 能成为赢家，返回 <code>true</code> 。</p>

<p><strong>注意</strong>，如果两个玩家得分相等，同样认为玩家 1 是游戏的赢家。你可以假设每个玩家的玩法都会使他的分数最大化。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong>nums = [1,5,2]</p>

<p><strong>输出：</strong>false</p>

<p><strong>解释：</strong></p>

<ul>
    <li>玩家 1 必须先取 1 或 2，两种选择都会导致相同的结果。</li>
    <li>如果玩家 1 取 1，数组变为&nbsp;<code>[5, 2]</code>。玩家 2 取 5，剩下 2 给玩家 1。</li>
    <li>如果玩家 1 取 2，数组变为&nbsp;<code>[1, 5]</code>。玩家 2 取 5，剩下 1 给玩家 1。</li>
    <li>无论哪种情况，玩家 1 最终得到&nbsp;<code>1 + 2 = 3</code>，玩家 2 得到&nbsp;<code>5</code>。玩家 1 永远无法获胜，所以返回&nbsp;<code>false</code>。</li>
</ul>
</div>

<p><strong>示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong>nums = [1,5,233,7]</p>

<p><strong>输出：</strong>true</p>

<p><strong>解释： </strong></p>

<ul>
    <li>玩家 1 先取 1，剩下&nbsp;<code>[5,233,7]</code>。然后玩家 2 必须在 5 和 7 之间选择，无论玩家 2 选择哪个数字，玩家 1 在下一次回合都可以取 233。</li>
    <li>玩家 1 的得分（234）高于玩家 2（12），所以返回&nbsp;<code>true</code>。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 20</code></li>
    <li><code>0 &lt;= nums[i] &lt;= 10<sup>7</sup></code></li>
</ul>

## 解题思路

**记忆化搜索**

两人轮流取两端，求先手得分是否不少于后手。枚举取法树会重复同一区间。

$\textit{dfs}(i,j)$ 表示当前玩家在 $[i,j]$ 上相对对手的最大分差：取左得 $\textit{nums}[i]-\textit{dfs}(i+1,j)$，取右对称。先手获胜当且仅当 $\textit{dfs}(0,n-1)\ge 0$。

区间状态 $O(n^2)$，记忆化后每人总是面对已经最优的残局。

## 解题过程

我们设计一个函数 $\textit{dfs}(i, j)$，表示从第 $i$ 个数到第 $j$ 个数，当前玩家与另一个玩家的得分之差的最大值。那么答案就是 $\textit{dfs}(0, n - 1) \geq 0$。

函数 $\textit{dfs}(i, j)$ 的计算方法如下：

- 如果 $i > j$，说明当前没有数字了，所以当前玩家没有分数可以拿，差值为 $0$，即 $\textit{dfs}(i, j) = 0$。
- 否则，当前玩家有两种选择，如果选择第 $i$ 个数，那么当前玩家与另一个玩家的得分之差为 $\textit{nums}[i] - \textit{dfs}(i + 1, j)$；如果选择第 $j$ 个数，那么当前玩家与另一个玩家的得分之差为 $\textit{nums}[j] - \textit{dfs}(i, j - 1)$。当前玩家会选择两种情况中差值较大的情况，也就是说 $\textit{dfs}(i, j) = \max(\textit{nums}[i] - \textit{dfs}(i + 1, j), \textit{nums}[j] - \textit{dfs}(i, j - 1))$。

最后，我们只需要判断 $\textit{dfs}(0, n - 1) \geq 0$ 即可。

为了避免重复计算，我们可以使用记忆化搜索的方法，用一个数组 $f$ 记录所有的 $\textit{dfs}(i, j)$ 的值，当函数再次被调用到时，我们可以直接从 $f$ 中取出答案而不需要重新计算。

时间复杂度 $O(n^2)$，空间复杂度 $O(n^2)$。其中 $n$ 是数组 $\textit{nums}$ 的长度。

## TypeScript 答案

```ts
function predictTheWinner(nums: number[]): boolean {
    const n = nums.length;
    const f: number[][] = Array.from({ length: n }, () => Array(n).fill(0));
    const dfs = (i: number, j: number): number => {
        if (i > j) {
            return 0;
        }
        if (f[i][j] === 0) {
            f[i][j] = Math.max(nums[i] - dfs(i + 1, j), nums[j] - dfs(i, j - 1));
        }
        return f[i][j];
    };
    return dfs(0, n - 1) >= 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0486.Predict%20the%20Winner/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
