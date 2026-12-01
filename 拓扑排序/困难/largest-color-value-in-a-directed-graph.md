# 1857. 有向图中最大颜色值

拓扑排序 · 困难　|　[力扣原题](https://leetcode.cn/problems/largest-color-value-in-a-directed-graph/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个&nbsp;<strong>有向图</strong>&nbsp;，它含有&nbsp;<code>n</code>&nbsp;个节点和 <code>m</code>&nbsp;条边。节点编号从&nbsp;<code>0</code> 到&nbsp;<code>n - 1</code>&nbsp;。</p>

<p>给你一个字符串&nbsp;<code>colors</code> ，其中&nbsp;<code>colors[i]</code>&nbsp;是小写英文字母，表示图中第 <code>i</code>&nbsp;个节点的 <b>颜色</b>&nbsp;（下标从 <strong>0</strong>&nbsp;开始）。同时给你一个二维数组&nbsp;<code>edges</code>&nbsp;，其中&nbsp;<code>edges[j] = [a<sub>j</sub>, b<sub>j</sub>]</code>&nbsp;表示从节点&nbsp;<code>a<sub>j</sub></code>&nbsp;到节点&nbsp;<code>b<sub>j</sub></code><sub>&nbsp;</sub>有一条&nbsp;<strong>有向边</strong>&nbsp;。</p>

<p>图中一条有效 <strong>路径</strong>&nbsp;是一个点序列&nbsp;<code>x<sub>1</sub> -&gt; x<sub>2</sub> -&gt; x<sub>3</sub> -&gt; ... -&gt; x<sub>k</sub></code>&nbsp;，对于所有&nbsp;<code>1 &lt;= i &lt; k</code>&nbsp;，从&nbsp;<code>x<sub>i</sub></code> 到&nbsp;<code>x<sub>i+1</sub></code>&nbsp;在图中有一条有向边。路径的 <strong>颜色值</strong>&nbsp;是路径中 <strong>出现次数最多</strong> 颜色的节点数目。</p>

<p>请你返回给定图中有效路径里面的&nbsp;<strong>最大颜色值</strong><strong>&nbsp;。</strong>如果图中含有环，请返回 <code>-1</code>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1800-1899/1857.Largest%20Color%20Value%20in%20a%20Directed%20Graph/images/leet1.png" style="width: 400px; height: 182px;" /></p>

<pre>
<b>输入：</b>colors = "abaca", edges = [[0,1],[0,2],[2,3],[3,4]]
<b>输出：</b>3
<b>解释：</b>路径 0 -&gt; 2 -&gt; 3 -&gt; 4 含有 3 个颜色为 "a" 的节点（上图中的红色节点）。
</pre>

<p><strong>示例 2：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1800-1899/1857.Largest%20Color%20Value%20in%20a%20Directed%20Graph/images/leet2.png" style="width: 85px; height: 85px;" /></p>

<pre>
<b>输入：</b>colors = "a", edges = [[0,0]]
<b>输出：</b>-1
<b>解释：</b>从 0 到 0 有一个环。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == colors.length</code></li>
    <li><code>m == edges.length</code></li>
    <li><code>1 &lt;= n &lt;= 10<sup>5</sup></code></li>
    <li><code>0 &lt;= m &lt;= 10<sup>5</sup></code></li>
    <li><code>colors</code>&nbsp;只含有小写英文字母。</li>
    <li><code>0 &lt;= a<sub>j</sub>, b<sub>j</sub>&nbsp;&lt; n</code></li>
</ul>

## 解题思路

**拓扑排序 + 动态规划**

有向图路径上某种颜色出现次数的最大值，若存在环则无解。路径条数指数级， $n,m\le 10^5$，不能枚举路径。

拓扑序保证每个点在其前驱之后处理。 $dp[i][c]$ 表示到达 $i$ 时颜色 $c$ 的最大次数，沿出边把 $26$ 维取 $\max$ 并加上终点自身颜色。若出队点数不足 $n$ 则有环。

## 解题过程

求出每个点的入度，进行拓扑排序。

定义一个二维数组 $dp$，其中 $dp[i][j]$ 表示从起点到 $i$ 点，颜色为 $j$ 的节点数目。

从 $i$ 点出发，遍历所有出边 $i \to j$，更新 $dp[j][k] = \max(dp[j][k], dp[i][k] + (c = k))$，其中 $c$ 是 $j$ 点的颜色。

答案为数组 $dp$ 中的最大值。

如果图中有环，则无法遍历完所有点，返回 $-1$。

时间复杂度 $O((n + m)|\Sigma|)$，空间复杂度 $O(m + n|\Sigma|)$。其中 $|\Sigma|$ 是字母表大小，这里为 $26$，而且 $n$ 和 $m$ 分别是节点数和边数。

## TypeScript 答案

```ts
function largestPathValue(colors: string, edges: number[][]): number {
    const n = colors.length;
    const indeg = Array(n).fill(0);
    const g: Map<number, number[]> = new Map();
    for (const [a, b] of edges) {
        if (!g.has(a)) g.set(a, []);
        g.get(a)!.push(b);
        indeg[b]++;
    }
    const q: number[] = [];
    const dp: number[][] = Array.from({ length: n }, () => Array(26).fill(0));
    for (let i = 0; i < n; i++) {
        if (indeg[i] === 0) {
            q.push(i);
            const c = colors.charCodeAt(i) - 97;
            dp[i][c]++;
        }
    }
    let cnt = 0;
    let ans = 1;
    while (q.length) {
        const i = q.pop()!;
        cnt++;
        if (g.has(i)) {
            for (const j of g.get(i)!) {
                indeg[j]--;
                if (indeg[j] === 0) q.push(j);
                const c = colors.charCodeAt(j) - 97;
                for (let k = 0; k < 26; k++) {
                    dp[j][k] = Math.max(dp[j][k], dp[i][k] + (c === k ? 1 : 0));
                    ans = Math.max(ans, dp[j][k]);
                }
            }
        }
    }
    return cnt < n ? -1 : ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1800-1899/1857.Largest%20Color%20Value%20in%20a%20Directed%20Graph/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
