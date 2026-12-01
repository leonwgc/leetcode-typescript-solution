# 3650. 边反转的最小路径总成本

最短路 · 中等　|　[力扣原题](https://leetcode.cn/problems/minimum-cost-path-with-edge-reversals/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个包含 <code>n</code> 个节点的有向带权图，节点编号从 <code>0</code> 到 <code>n - 1</code>。同时给你一个数组 <code>edges</code>，其中 <code>edges[i] = [u<sub>i</sub>, v<sub>i</sub>, w<sub>i</sub>]</code> 表示一条从节点 <code>u<sub>i</sub></code> 到节点 <code>v<sub>i</sub></code> 的有向边，其成本为 <code>w<sub>i</sub></code>。</p>

<p>每个节点 <code>u<sub>i</sub></code> 都有一个 <strong>最多可使用一次</strong> 的开关：当你到达 <code>u<sub>i</sub></code> 且尚未使用其开关时，你可以对其一条入边 <code>v<sub>i</sub></code> → <code>u<sub>i</sub></code> 激活开关，将该边反转为 <code>u<sub>i</sub></code> → <code>v<sub>i</sub></code> 并&nbsp;<strong>立即&nbsp;</strong>穿过它。</p>

<p>反转仅对那一次移动有效，使用反转边的成本为 <code>2 * w<sub>i</sub></code>。</p>

<p>返回从节点 <code>0</code> 到达节点 <code>n - 1</code> 的&nbsp;<strong>最小&nbsp;</strong>总成本。如果无法到达，则返回 -1。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">n = 4, edges = [[0,1,3],[3,1,1],[2,3,4],[0,2,2]]</span></p>

<p><strong>输出:</strong> <span class="example-io">5</span></p>

<p><strong>解释: </strong></p>

<p><strong><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3600-3699/3650.Minimum%20Cost%20Path%20with%20Edge%20Reversals/images/e1drawio.png" style="width: 171px; height: 111px;" /></strong></p>

<ul>
    <li>使用路径 <code>0 → 1</code> (成本 3)。</li>
    <li>在节点 1，将原始边 <code>3 → 1</code> 反转为 <code>1 → 3</code> 并穿过它，成本为 <code>2 * 1 = 2</code>。</li>
    <li>总成本为 <code>3 + 2 = 5</code>。</li>
</ul>
</div>

<p><strong class="example">示例 2:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">n = 4, edges = [[0,2,1],[2,1,1],[1,3,1],[2,3,3]]</span></p>

<p><strong>输出:</strong> <span class="example-io">3</span></p>

<p><strong>解释:</strong></p>

<ul>
    <li>不需要反转。走路径 <code>0 → 2</code> (成本 1)，然后 <code>2 → 1</code> (成本 1)，再然后 <code>1 → 3</code> (成本 1)。</li>
    <li>总成本为 <code>1 + 1 + 1 = 3</code>。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>2 &lt;= n &lt;= 5 * 10<sup>4</sup></code></li>
    <li><code>1 &lt;= edges.length &lt;= 10<sup>5</sup></code></li>
    <li><code>edges[i] = [u<sub>i</sub>, v<sub>i</sub>, w<sub>i</sub>]</code></li>
    <li><code>0 &lt;= u<sub>i</sub>, v<sub>i</sub> &lt;= n - 1</code></li>
    <li><code>1 &lt;= w<sub>i</sub> &lt;= 1000</code></li>
</ul>

## 解题思路

**Dijkstra 算法**

沿原方向走边权为 $w$，反向走代价为 $2w$。求 $0$ 到 $n-1$ 的最小代价。若对每条路径枚举翻转集合，边数会使方案爆炸。

把反向边显式建进图： $(u,v,w)$ 保留正向，并加 $(v,u,2w)$。问题化为普通非负权最短路。

堆优化 Dijkstra 从 $0$ 出发，首次弹出 $n-1$ 即为答案；堆空则不可达。每条原边对应两条有向边，复杂度与 $m\log m$ 同阶。

## 解题过程

我们可以按照题目描述，构造一个有向图 $g$，其中每条边 $(u, v)$ 有两种走法：

- 直接走，花费 $w$，对应边 $(u, v)$。
- 反转走，花费 $2w$，对应边 $(v, u)$。

然后我们可以使用 Dijkstra 算法在图 $G$ 上求解从节点 $0$ 到节点 $n-1$ 的最短路径，即为所求的最小总成本。

具体地，我们定义一个优先队列 $pq$，其中每个元素为一个二元组 $(d, u)$，表示当前到达节点 $u$ 的最小花费为 $d$。我们还定义一个数组 $\textit{dist}$，其中 $\textit{dist}[u]$ 表示从节点 $0$ 到节点 $u$ 的最小花费。初始时，我们将 $\textit{dist}[0] = 0$，其他节点的花费均设为无穷大，并将 $(0, 0)$ 入队。

在每次迭代中，我们从优先队列中取出花费最小的节点 $(d, u)$，如果 $d$ 大于 $\textit{dist}[u]$，则跳过该节点。否则，我们遍历节点 $u$ 的所有邻居节点 $v$，计算通过节点 $u$ 到达节点 $v$ 的新花费 $nd = d + w$，如果 $nd$ 小于 $\textit{dist}[v]$，则更新 $\textit{dist}[v] = nd$ 并将 $(nd, v)$ 入队。

当我们取出节点 $n-1$ 时，此时的 $d$ 即为从节点 $0$ 到节点 $n-1$ 的最小总成本。如果优先队列为空且未取出节点 $n-1$，则说明无法到达节点 $n-1$，返回 -1。

时间复杂度 $O(n + m \log m)$，空间复杂度 $O(n + m)$。其中 $n$ 和 $m$ 分别为节点数和边数。

## TypeScript 答案

```ts
function minCost(n: number, edges: number[][]): number {
    const g: number[][][] = Array.from({ length: n }, () => []);
    for (const [u, v, w] of edges) {
        g[u].push([v, w]);
        g[v].push([u, w * 2]);
    }
    const dist: number[] = Array(n).fill(Infinity);
    dist[0] = 0;
    const pq = new PriorityQueue<number[]>((a, b) => a[0] - b[0]);
    pq.enqueue([0, 0]);
    while (!pq.isEmpty()) {
        const [d, u] = pq.dequeue();
        if (d > dist[u]) {
            continue;
        }
        if (u === n - 1) {
            return d;
        }
        for (const [v, w] of g[u]) {
            const nd = d + w;
            if (nd < dist[v]) {
                dist[v] = nd;
                pq.enqueue([nd, v]);
            }
        }
    }
    return -1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3600-3699/3650.Minimum%20Cost%20Path%20with%20Edge%20Reversals/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
