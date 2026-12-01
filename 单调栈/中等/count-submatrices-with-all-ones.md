# 1504. 统计全 1 子矩形

单调栈 · 中等　|　[力扣原题](https://leetcode.cn/problems/count-submatrices-with-all-ones/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个&nbsp;<code>m x n</code>&nbsp;的二进制矩阵&nbsp;<code>mat</code>&nbsp;，请你返回有多少个&nbsp;<strong>子矩形</strong>&nbsp;的元素全部都是 1 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1500-1599/1504.Count%20Submatrices%20With%20All%20Ones/images/ones1-grid.jpg" /></p>

<pre>
<strong>输入：</strong>mat = [[1,0,1],[1,1,0],[1,1,0]]
<strong>输出：</strong>13
<strong>解释：
</strong>有 <strong>6</strong>&nbsp;个 1x1 的矩形。
有 <strong>2</strong> 个 1x2 的矩形。
有 <strong>3</strong> 个 2x1 的矩形。
有 <strong>1</strong> 个 2x2 的矩形。
有 <strong>1</strong> 个 3x1 的矩形。
矩形数目总共 = 6 + 2 + 3 + 1 + 1 = <strong>13</strong>&nbsp;。
</pre>

<p><strong>示例 2：</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1500-1599/1504.Count%20Submatrices%20With%20All%20Ones/images/ones2-grid.jpg" /></p>

<pre>
<strong>输入：</strong>mat = [[0,1,1,0],[0,1,1,1],[1,1,1,0]]
<strong>输出：</strong>24
<strong>解释：</strong>
有 <strong>8</strong> 个 1x1 的子矩形。
有 <strong>5</strong> 个 1x2 的子矩形。
有 <strong>2</strong> 个 1x3 的子矩形。
有 <strong>4</strong> 个 2x1 的子矩形。
有 <strong>2</strong> 个 2x2 的子矩形。
有 <strong>2</strong> 个 3x1 的子矩形。
有 <strong>1</strong> 个 3x2 的子矩形。
矩形数目总共 = 8 + 5 + 2 + 4 + 2 + 2 + 1 = <strong>24</strong><strong> 。</strong>

</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= m, n &lt;= 150</code></li>
    <li><code>mat[i][j]</code>&nbsp;仅包含&nbsp;<code>0</code>&nbsp;或&nbsp;<code>1</code></li>
</ul>

## 解题思路

**单调栈**

方法一里，每个右下角仍要从当前行向上扫描 $O(m)$ 行，再把沿途最小宽度累加进去，总时间是 $O(m^2n)$。矩阵边长可达 $150$，这一层循环就是剩余的开销。

同一列上，一旦出现更窄的宽度，它上方每一行的贡献都会被这个宽度卡住，没有必要从当前行再逐行重扫。对每一列维护宽度严格递增的单调栈，栈顶就是上方最近的更窄位置：当前行到栈顶之间的最小宽度就是本行的 $g[i][j]$，栈顶及其上方的答案已经算好，直接沿用。每个格子至多入栈一次、出栈一次，向上的扫描就被摊成 $O(1)$。

## 解题过程

我们仍先预处理二维数组 $g$，其中 $g[i][j]$ 表示第 $i$ 行从第 $j$ 列向左连续 $1$ 的个数。

然后按列统计。对于第 $j$ 列，从上到下扫描每一行 $i$，并用单调栈保存三元组 $(w, r, c)$：宽度 $w$、所在行 $r$，以及以 $(r, j)$ 为右下角的全 $1$ 子矩阵个数 $c$。栈中的宽度保持严格递增。

处理 $g[i][j]$ 时，弹出所有宽度大于等于当前值的栈顶。若栈为空，则从第 $0$ 行到第 $i$ 行的最小宽度都是 $g[i][j]$，以 $(i, j)$ 为右下角的子矩阵个数为 $g[i][j] \times (i + 1)$。否则设栈顶为 $(w, r, c)$，第 $r$ 行及以上的贡献已经记在 $c$ 中，第 $r + 1$ 行到第 $i$ 行的最小宽度都是 $g[i][j]$，因此个数为 $c + g[i][j] \times (i - r)$。将该结果累加到答案，并把当前宽度、行号与这个个数压入栈中。

时间复杂度 $O(mn)$，空间复杂度 $O(mn)$。其中 $m$ 和 $n$ 分别是矩阵的行数和列数。

## TypeScript 答案

```ts
function numSubmat(mat: number[][]): number {
    const m = mat.length;
    const n = mat[0].length;
    const g: number[][] = Array.from({ length: m }, () => Array(n).fill(0));
    for (let i = 0; i < m; i++) {
        for (let j = 0; j < n; j++) {
            if (mat[i][j]) {
                g[i][j] = j === 0 ? 1 : 1 + g[i][j - 1];
            }
        }
    }
    let ans = 0;
    for (let j = 0; j < n; j++) {
        const stk: number[][] = [];
        for (let i = 0; i < m; i++) {
            const cur = g[i][j];
            while (stk.length > 0 && stk[stk.length - 1][0] >= cur) {
                stk.pop();
            }
            let cnt = cur * (i + 1);
            if (stk.length > 0) {
                const t = stk[stk.length - 1];
                cnt = t[2] + cur * (i - t[1]);
            }
            ans += cnt;
            stk.push([cur, i, cnt]);
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1500-1599/1504.Count%20Submatrices%20With%20All%20Ones/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
