# 3341. 到达最后一个房间的最少时间 I

最短路 · 中等　|　[力扣原题](https://leetcode.cn/problems/find-minimum-time-to-reach-last-room-i/)　|　[返回本类目录](../README.md)

## 题目

<p>有一个地窖，地窖中有&nbsp;<code>n x m</code>&nbsp;个房间，它们呈网格状排布。</p>

<p>给你一个大小为&nbsp;<code>n x m</code>&nbsp;的二维数组&nbsp;<code>moveTime</code>&nbsp;，其中&nbsp;<code>moveTime[i][j]</code>&nbsp;表示房间开启并可达所需的 <strong>最小</strong>&nbsp;秒数。你在时刻&nbsp;<code>t = 0</code>&nbsp;时从房间&nbsp;<code>(0, 0)</code>&nbsp;出发，每次可以移动到 <strong>相邻</strong>&nbsp;的一个房间。在 <strong>相邻</strong>&nbsp;房间之间移动需要的时间为 1 秒。</p>

<p>请你返回到达房间&nbsp;<code>(n - 1, m - 1)</code>&nbsp;所需要的&nbsp;<strong>最少</strong>&nbsp;时间。</p>

<p>如果两个房间有一条公共边（可以是水平的也可以是竖直的），那么我们称这两个房间是 <strong>相邻</strong>&nbsp;的。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>moveTime = [[0,4],[4,4]]</span></p>

<p><b>输出：</b>6</p>

<p><strong>解释：</strong></p>

<p>需要花费的最少时间为 6&nbsp;秒。</p>

<ul>
    <li>在时刻&nbsp;<code>t == 4</code>&nbsp;，从房间&nbsp;<code>(0, 0)</code> 移动到房间&nbsp;<code>(1, 0)</code>&nbsp;，花费 1 秒。</li>
    <li>在时刻&nbsp;<code>t == 5</code>&nbsp;，从房间&nbsp;<code>(1, 0)</code>&nbsp;移动到房间&nbsp;<code>(1, 1)</code>&nbsp;，花费 1&nbsp;秒。</li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>moveTime = [[0,0,0],[0,0,0]]</span></p>

<p><b>输出：</b>3</p>

<p><strong>解释：</strong></p>

<p>需要花费的最少时间为 3&nbsp;秒。</p>

<ul>
    <li>在时刻&nbsp;<code>t == 0</code>&nbsp;，从房间&nbsp;<code>(0, 0)</code> 移动到房间&nbsp;<code>(1, 0)</code>&nbsp;，花费 1 秒。</li>
    <li>在时刻&nbsp;<code>t == 1</code>&nbsp;，从房间&nbsp;<code>(1, 0)</code>&nbsp;移动到房间&nbsp;<code>(1, 1)</code>&nbsp;，花费 1&nbsp;秒。</li>
    <li>在时刻&nbsp;<code>t == 2</code>&nbsp;，从房间&nbsp;<code>(1, 1)</code> 移动到房间&nbsp;<code>(1, 2)</code>&nbsp;，花费 1 秒。</li>
</ul>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><span class="example-io"><b>输入：</b>moveTime = [[0,1],[1,2]]</span></p>

<p><b>输出：</b>3</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= n == moveTime.length &lt;= 50</code></li>
    <li><code>2 &lt;= m == moveTime[i].length &lt;= 50</code></li>
    <li><code>0 &lt;= moveTime[i][j] &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**Dijkstra 算法**

进入格子 $(x,y)$ 不得早于 $\textit{moveTime}[x][y]$，且每步耗时 $1$。边权非负但依赖到达时间，BFS 不再正确。

$n,m \le 50$，以时间为关键字的 Dijkstra 足够。松弛式为 $t=\max(\textit{moveTime}[x][y],\textit{dist}[i][j])+1$。

优先队列弹出终点时即为最短时间。

## 解题过程

我们定义一个二维数组 $\textit{dist}$，其中 $\textit{dist}[i][j]$ 表示从起点到达房间 $(i, j)$ 所需的最少时间。初始时，我们将 $\textit{dist}$ 数组中的所有元素设为无穷大，然后将起点 $(0, 0)$ 的 $\textit{dist}$ 值设为 $0$。

我们使用优先队列 $pq$ 存储每一个状态，其中每个状态由三个值 $(d, i, j)$ 组成，表示从起点到达房间 $(i, j)$ 所需的时间为 $d$。初始时，我们将起点 $(0, 0, 0)$ 加入到 $pq$ 中。

在每一次迭代中，我们取出 $pq$ 中的队首元素 $(d, i, j)$，如果 $(i, j)$ 是终点，那么我们返回 $d$。如果 $d$ 大于 $\textit{dist}[i][j]$，那么我们跳过这个状态。否则，我们枚举 $(i, j)$ 的四个相邻位置 $(x, y)$，如果 $(x, y)$ 在地图内，那么我们计算从 $(i, j)$ 到 $(x, y)$ 的最终时间 $t = \max(\textit{moveTime}[x][y], \textit{dist}[i][j]) + 1$，如果 $t$ 小于 $\textit{dist}[x][y]$，那么我们更新 $\textit{dist}[x][y]$ 的值，并将 $(t, x, y)$ 加入到 $pq$ 中。

时间复杂度 $O(nm \log (nm))$，空间复杂度 $O(nm)$。其中 $n$ 和 $m$ 分别是地图的行数和列数。

## TypeScript 答案

```ts
function minTimeToReach(moveTime: number[][]): number {
    const n = moveTime.length;
    const m = moveTime[0].length;
    const dist = Array.from({ length: n }, () => Array(m).fill(Infinity));
    dist[0][0] = 0;
    type Node = [number, number, number];
    const pq = new PriorityQueue<Node>((a, b) => a[0] - b[0]);
    pq.enqueue([0, 0, 0]);
    const dirs = [-1, 0, 1, 0, -1];
    while (!pq.isEmpty()) {
        const [d, i, j] = pq.dequeue();
        if (d > dist[i][j]) continue;
        if (i === n - 1 && j === m - 1) return d;
        for (let k = 0; k < 4; ++k) {
            const x = i + dirs[k];
            const y = j + dirs[k + 1];
            if (x >= 0 && x < n && y >= 0 && y < m) {
                const t = Math.max(moveTime[x][y], d) + 1;
                if (t < dist[x][y]) {
                    dist[x][y] = t;
                    pq.enqueue([t, x, y]);
                }
            }
        }
    }
    return -1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3300-3399/3341.Find%20Minimum%20Time%20to%20Reach%20Last%20Room%20I/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
