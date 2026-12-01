# 面试题 08.12. 八皇后

回溯 · 困难　|　[力扣原题](https://leetcode.cn/problems/eight-queens-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>设计一种算法，打印 N 皇后在 N &times; N 棋盘上的各种摆法，其中每个皇后都不同行、不同列，也不在对角线上。这里的&ldquo;对角线&rdquo;指的是所有的对角线，不只是平分整个棋盘的那两条对角线。</p>

<p><strong>注意：</strong>本题相对原题做了扩展</p>

<p><strong>示例:</strong></p>

<pre><strong> 输入</strong>：4
<strong> 输出</strong>：[[&quot;.Q..&quot;,&quot;...Q&quot;,&quot;Q...&quot;,&quot;..Q.&quot;],[&quot;..Q.&quot;,&quot;Q...&quot;,&quot;...Q&quot;,&quot;.Q..&quot;]]
<strong> 解释</strong>: 4 皇后问题存在如下两个不同的解法。
[
&nbsp;[&quot;.Q..&quot;, &nbsp;// 解法 1
&nbsp; &quot;...Q&quot;,
&nbsp; &quot;Q...&quot;,
&nbsp; &quot;..Q.&quot;],

&nbsp;[&quot;..Q.&quot;, &nbsp;// 解法 2
&nbsp; &quot;Q...&quot;,
&nbsp; &quot;...Q&quot;,
&nbsp; &quot;.Q..&quot;]
]
</pre>

## 解题思路

**DFS(回溯)**

在 $n$ 列上放 $n$ 个互不攻击的皇后。枚举排列再检查对角线，排列数为 $n!$，检查代价额外线性。

按行放置时，冲突只发生在列与两条对角线上，可用数组 $O(1)$ 查询。

$\textit{col}[j]$、 $dg[i+j]$、 $\textit{udg}[n-i+j]$ 标记占用； $\textit{dfs}(i)$ 尝试第 $i$ 行各列，成功则改棋盘并递归，返回后恢复。 $n$ 不大，回溯足以列出全部棋盘。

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

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/08.12.Eight%20Queens/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
