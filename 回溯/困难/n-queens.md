# 51. N 皇后

回溯 · 困难　|　[力扣原题](https://leetcode.cn/problems/n-queens/)　|　[返回本类目录](../README.md)

## 题目

<p>按照国际象棋的规则，皇后可以攻击与之处在同一行或同一列或同一斜线上的棋子。</p>

<p><strong>n&nbsp;皇后问题</strong> 研究的是如何将 <code>n</code>&nbsp;个皇后放置在 <code>n×n</code> 的棋盘上，并且使皇后彼此之间不能相互攻击。</p>

<p>给你一个整数 <code>n</code> ，返回所有不同的&nbsp;<strong>n<em>&nbsp;</em>皇后问题</strong> 的解决方案。</p>

<div class="original__bRMd">
<div>
<p>每一种解法包含一个不同的&nbsp;<strong>n 皇后问题</strong> 的棋子放置方案，该方案中 <code>'Q'</code> 和 <code>'.'</code> 分别代表了皇后和空位。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0000-0099/0051.N-Queens/images/queens.jpg" style="width: 600px; height: 268px;" />
<pre>
<strong>输入：</strong>n = 4
<strong>输出：</strong>[[".Q..","...Q","Q...","..Q."],["..Q.","Q...","...Q",".Q.."]]
<strong>解释：</strong>如上图所示，4 皇后问题存在两个不同的解法。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 1
<strong>输出：</strong>[["Q"]]
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 9</code></li>
</ul>
</div>
</div>

## 解题思路

**DFS(回溯)**

皇后不能同行、同列或同对角线。若枚举列的全排列再检查对角线， $n \le 9$ 时至多 $9!$ 种排列可以搜完，但冲突往往在中途已经出现，等到整盘放完才验证会浪费大量搜索，棋盘字符串也只能在叶子处构造。

一行恰好一个皇后之后，冲突只可能来自同列或同对角线。同一列、同一正对角线 $i+j$、同一反对角线 $n-i+j$ 都可以用数组在 $O(1)$ 时间内查询与更新。

为此我们按行搜索，只在三个标记均空闲时落子，并在棋盘上同步写入，回溯时撤销标记。

## 解题过程

我们定义三个数组 $\textit{col}$, $dg$ 和 $\textit{udg}$，分别表示列、正对角线和反对角线上的是否有皇后，如果位置 $(i, j)$ 有皇后，那么 $\textit{col}[j]$, $dg[i + j]$ 和 $\textit{udg}[n - i + j]$ 都为 $1$。另外，我们用一个数组 $g$ 记录当前棋盘的状态，初始时 $g$ 中的所有元素都是 `'.'`。

接下来，我们定义一个函数 $\textit{dfs}(i)$，表示从第 $i$ 行开始放置皇后。

在 $\textit{dfs}(i)$ 中，如果 $i=n$，说明我们已经完成了所有皇后的放置，我们将当前 $g$ 放入答案数组中，递归结束。

否则，我们枚举当前行的每一列 $j$，如果位置 $(i, j)$ 没有皇后，即 $\textit{col}[j]$, $dg[i + j]$ 和 $\textit{udg}[n - i + j]$ 都为 $0$，那么我们可以放置皇后，即把 $g[i][j]$ 改为 `'Q'`，并将 $\textit{col}[j]$, $dg[i + j]$ 和 $\textit{udg}[n - i + j]$ 都置为 $1$，然后继续搜索下一行，即调用 $\textit{dfs}(i + 1)$，递归结束后，我们需要将 $g[i][j]$ 改回 `'.'` 并将 $\textit{col}[j]$, $dg[i + j]$ 和 $\textit{udg}[n - i + j]$ 都置为 $0$。

在主函数中，我们调用 $\textit{dfs}(0)$ 开始递归，最后返回答案数组即可。

时间复杂度 $O(n^2n!)$，空间复杂度 $O(n)$。其中 $n$ 是题目给定的整数。

## TypeScript 答案

```ts
function solveNQueens(n: number): string[][] {
    const col: number[] = Array(n).fill(0);
    const dg: number[] = Array(n << 1).fill(0);
    const udg: number[] = Array(n << 1).fill(0);
    const ans: string[][] = [];
    const t: string[][] = Array.from({ length: n }, () => Array(n).fill('.'));
    const dfs = (i: number) => {
        if (i === n) {
            ans.push(t.map(x => x.join('')));
            return;
        }
        for (let j = 0; j < n; ++j) {
            if (col[j] + dg[i + j] + udg[n - i + j] === 0) {
                t[i][j] = 'Q';
                col[j] = dg[i + j] = udg[n - i + j] = 1;
                dfs(i + 1);
                col[j] = dg[i + j] = udg[n - i + j] = 0;
                t[i][j] = '.';
            }
        }
    };
    dfs(0);
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0051.N-Queens/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
