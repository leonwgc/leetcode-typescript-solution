# 3600. 升级后最大生成树稳定性

最小生成树 · 困难　|　[力扣原题](https://leetcode.cn/problems/maximize-spanning-tree-stability-with-upgrades/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数 <code>n</code>，表示编号从 0 到 <code>n - 1</code> 的 <code>n</code> 个节点，以及一个 <code>edges</code> 列表，其中 <code>edges[i] = [u<sub>i</sub>, v<sub>i</sub>, s<sub>i</sub>, must<sub>i</sub>]</code>：</p>

<ul>
    <li><code>u<sub>i</sub></code> 和 <code>v<sub>i</sub></code> 表示节点 <code>u<sub>i</sub></code> 和 <code>v<sub>i</sub></code> 之间的一条无向边。</li>
    <li><code>s<sub>i</sub></code> 是该边的强度。</li>
    <li><code>must<sub>i</sub></code> 是一个整数（0 或 1）。如果 <code>must<sub>i</sub> == 1</code>，则该边&nbsp;<strong>必须&nbsp;</strong>包含在生成树中，且&nbsp;<strong>不能</strong><strong>升级&nbsp;</strong>。</li>
</ul>

<p>你还有一个整数 <code>k</code>，表示你可以执行的最多&nbsp;<strong>升级&nbsp;</strong>次数。每次升级会使边的强度&nbsp;<strong>翻倍&nbsp;</strong>，且每条可升级边（即 <code>must<sub>i</sub> == 0</code>）最多只能升级一次。</p>

<p>一个生成树的&nbsp;<strong>稳定性&nbsp;</strong>定义为其中所有边的&nbsp;<strong>最小&nbsp;</strong>强度。</p>

<p>返回任何有效生成树可能达到的&nbsp;<strong>最大&nbsp;</strong>稳定性。如果无法连接所有节点，返回 <code>-1</code>。</p>

<p><strong>注意：</strong> 图的一个&nbsp;<strong>生成树</strong>（<strong>spanning tree</strong>）是该图中边的一个子集，它满足以下条件：</p>

<ul>
    <li>将所有节点连接在一起（即图是&nbsp;<strong>连通的&nbsp;</strong>）。</li>
    <li><strong>不</strong><em>&nbsp;</em>形成任何环。</li>
    <li>包含&nbsp;<strong>恰好</strong> <code>n - 1</code> 条边，其中 <code>n</code> 是图中节点的数量。</li>
</ul>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 3, edges = [[0,1,2,1],[1,2,3,0]], k = 1</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>边 <code>[0,1]</code> 强度为 2，必须包含在生成树中。</li>
    <li>边 <code>[1,2]</code> 是可选的，可以使用一次升级将其强度从 3 提升到 6。</li>
    <li>最终的生成树包含这两条边，强度分别为 2 和 6。</li>
    <li>生成树中的最小强度是 2，即最大可能稳定性。</li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 3, edges = [[0,1,4,0],[1,2,3,0],[0,2,1,0]], k = 2</span></p>

<p><strong>输出：</strong> <span class="example-io">6</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>所有边都是可选的，且最多可以进行 <code>k = 2</code> 次升级。</li>
    <li>将边 <code>[0,1]</code> 从 4 升级到 8，将边 <code>[1,2]</code> 从 3 升级到 6。</li>
    <li>生成树包含这两条边，强度分别为 8 和 6。</li>
    <li>生成树中的最小强度是 6，即最大可能稳定性。</li>
</ul>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 3, edges = [[0,1,1,1],[1,2,1,1],[2,0,1,1]], k = 0</span></p>

<p><strong>输出：</strong> <span class="example-io">-1</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>所有边都是必选的，构成了一个环，这违反了生成树无环的性质。因此返回 -1。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= n &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= edges.length &lt;= 10<sup>5</sup></code></li>
    <li><code>edges[i] = [u<sub>i</sub>, v<sub>i</sub>, s<sub>i</sub>, must<sub>i</sub>]</code></li>
    <li><code>0 &lt;= u<sub>i</sub>, v<sub>i</sub> &lt; n</code></li>
    <li><code>u<sub>i</sub> != v<sub>i</sub></code></li>
    <li><code>1 &lt;= s<sub>i</sub> &lt;= 10<sup>5</sup></code></li>
    <li><code>must<sub>i</sub></code> 是 <code>0</code> 或 <code>1</code>。</li>
    <li><code>0 &lt;= k &lt;= n</code></li>
    <li>没有重复的边。</li>
</ul>

## 解题思路

**二分查找 + 并查集**

若枚举生成树并再枚举至多 $k$ 次升级，方案数为指数级，在 $n,m\le 10^5$ 下不可行。稳定性由树上最小边权决定，因此「能否达到稳定性 $x$」对 $x$ 单调，可将最大值转化为判定。

必选边不能升级，其最小强度 $mn$ 构成上界；若必选边成环，或将全部边并入后仍不连通，则无解。

为此，对阈值 $\textit{lim}$ 先并入强度不小于 $\textit{lim}$ 的边，再至多用 $k$ 次升级并入满足 $2s\ge \textit{lim}$ 的边。并查集维护连通性，即可在对数次判定中求出最大可行稳定性。

## 解题过程

根据题目描述，对于一个生成树来说，稳定性由其中最小强度的边决定。如果一个稳定性 $x$ 是可行的，那么对于任何 $y < x$，稳定性 $y$ 也是可行的。因此，我们可以使用二分查找来寻找最大稳定性。

我们首先将所有必选边加入并查集，并记录其中的最小强度 $mn$。如果必选边之间存在环，直接返回 $-1$。接着将所有边加入并查集，如果最终并查集的连通分量数大于 $1$，说明无法连接所有节点，返回 $-1$。

接下来，我们在 $[1, mn]$ 的范围内进行二分查找。我们定义一个函数 $\textit{check}(\textit{lim})$ 来检查是否存在一个生成树，其稳定性至少为 $\textit{lim}$。在 $\textit{check}$ 函数中，我们首先将所有强度不小于 $\textit{lim}$ 的边加入并查集。然后我们尝试使用升级次数来连接剩余的边，条件是边的强度至少为 $\textit{lim}/2$（因为升级后强度翻倍）。如果最终并查集的连通分量数为 $1$，说明存在一个生成树满足条件。

时间复杂度 $O((m \alpha(n) + n) \log M)$，空间复杂度 $O(n)$。其中 $m$ 和 $n$ 分别是边的数量和节点数量，而 $M$ 是边强度的最大值。

## TypeScript 答案

```ts
class UnionFind {
    p: number[];
    size: number[];
    cnt: number;

    constructor(n: number) {
        this.p = Array.from({ length: n }, (_, i) => i);
        this.size = new Array(n).fill(1);
        this.cnt = n;
    }

    find(x: number): number {
        if (this.p[x] !== x) {
            this.p[x] = this.find(this.p[x]);
        }
        return this.p[x];
    }

    union(a: number, b: number): boolean {
        const pa = this.find(a);
        const pb = this.find(b);
        if (pa === pb) return false;

        if (this.size[pa] > this.size[pb]) {
            this.p[pb] = pa;
            this.size[pa] += this.size[pb];
        } else {
            this.p[pa] = pb;
            this.size[pb] += this.size[pa];
        }

        this.cnt--;
        return true;
    }
}

let N: number;
let E: number[][];
let K: number;

function check(lim: number): boolean {
    const uf = new UnionFind(N);

    for (const [u, v, s] of E) {
        if (s >= lim) {
            uf.union(u, v);
        }
    }

    let rem = K;
    for (const [u, v, s] of E) {
        if (s * 2 >= lim && rem > 0) {
            if (uf.union(u, v)) {
                rem--;
            }
        }
    }

    return uf.cnt === 1;
}

function maxStability(n: number, edges: number[][], k: number): number {
    N = n;
    E = edges;
    K = k;

    const uf = new UnionFind(n);
    let mn = 1e6;

    for (const [u, v, s, must] of edges) {
        if (must) {
            mn = Math.min(mn, s);
            if (!uf.union(u, v)) return -1;
        }
    }

    for (const [u, v] of edges) {
        uf.union(u, v);
    }

    if (uf.cnt > 1) return -1;

    let l = 1,
        r = mn;

    while (l < r) {
        const mid = (l + r + 1) >> 1;
        if (check(mid)) {
            l = mid;
        } else {
            r = mid - 1;
        }
    }

    return l;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3600-3699/3600.Maximize%20Spanning%20Tree%20Stability%20with%20Upgrades/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
