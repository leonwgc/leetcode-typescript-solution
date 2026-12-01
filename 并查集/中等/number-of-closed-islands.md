# 1254. 统计封闭岛屿的数目

并查集 · 中等　|　[力扣原题](https://leetcode.cn/problems/number-of-closed-islands/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个由 <code>0</code>（陆地）和 <code>1</code>（水域）组成的二维网格 <code>grid</code>。一个岛屿是由 <code><font face="monospace">0</font></code> 组成的、在上下左右四个方向上连通的极大区域，而一个封闭岛屿是指一个被 <code>1</code> 从四周（左、上、右、下）<strong>完全&nbsp;</strong>包围的岛屿。</p>

<p>返回封闭岛屿的数量。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1200-1299/1254.Number%20of%20Closed%20Islands/images/sample_3_1610.png" style="width: 250px; height: 157px;" /></p>

<p><strong>输入：</strong> <span class="example-io">grid = [[1,1,1,1,1,1,1,0],[1,0,0,0,0,1,1,0],[1,0,1,0,1,1,1,0],[1,0,0,0,0,1,0,1],[1,1,1,1,1,1,1,0]]</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>网格中包含四个由 0 组成的岛屿。</li>
    <li>横跨第 1 行至第 3 行、第 1 列至第 4 列的岛屿被 1 完全包围。它还包围了位于第 2 行、第 2 列的水域单元格。因此，它是一个封闭岛屿。</li>
    <li>位于第 3 行、第 6 列的单个 0 在上下左右四个方向上都被 1 包围，因此它也是一个封闭岛屿。</li>
    <li>剩余的两个岛屿都位于第 7 列，该列处于网格边界上，因此它们都不是封闭岛屿。</li>
    <li>共有两个封闭岛屿，在图中以灰色表示，因此答案为 2。</li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1200-1299/1254.Number%20of%20Closed%20Islands/images/sample_4_1610.png" style="width: 200px; height: 123px;" /></p>

<p><strong>输入：</strong> <span class="example-io">grid = [[0,0,1,0,0],[0,1,0,1,0],[0,1,1,1,0]]</span></p>

<p><strong>输出：</strong> <span class="example-io">1</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>网格中包含三个由 0 组成的岛屿。</li>
    <li>位于第 1 行、第 2 列的单个 0，其上方、下方、左侧和右侧都是 1，因此它是一个封闭岛屿，在图中以灰色表示。</li>
    <li>由第 0 列的第 0 行至第 2 行，以及第 0 行、第 1 列组成的岛屿位于网格边界上，因此不是封闭岛屿。</li>
    <li>由第 4 列的第 0 行至第 2 行，以及第 0 行、第 3 列组成的岛屿同样位于网格边界上，因此不是封闭岛屿。</li>
    <li>共有一个封闭岛屿，因此答案为 1。</li>
</ul>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">grid = [[1,1,1,1,1,1,1],[1,0,0,0,0,0,1],[1,0,1,1,1,0,1],[1,0,1,0,1,0,1],[1,0,1,1,1,0,1],[1,0,0,0,0,0,1],[1,1,1,1,1,1,1]]</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>网格中包含两个由 0 组成的岛屿，其中一个位于另一个的内部。</li>
    <li>外层岛屿是由第 1 行至第 5 行、第 1 列至第 5 列的 0 组成的环形区域。它被外围一圈 1 包围，因此是一个封闭岛屿。</li>
    <li>内层岛屿是位于第 3 行、第 3 列的单个 0。它被内层一圈 1 包围，因此也是一个封闭岛屿。</li>
    <li>两个岛屿都是封闭岛屿，因此答案为 2。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= grid.length, grid[0].length &lt;= 100</code></li>
    <li><code>0 &lt;= grid[i][j] &lt;= 1</code></li>
</ul>

## 解题思路

**并查集**

DFS 依赖递归栈与现场改图。并查集把相邻陆地连成块，边界格子再与虚拟节点相连；统计根等于自身且未连到虚拟点的陆地即可。迭代合并避免递归，语义仍是「不与边界连通的陆地块」。

## 解题过程

我们可以用并查集维护每一块连通的陆地。

遍历矩阵，如果当前位置是在边界上，我们将其与虚拟节点 $m \times n$ 连接。如果当前位置是陆地，我们将其与下方和右方的陆地连接。

接着，我们再次遍历矩阵，对于每一块陆地，如果其根节点就是本身，那么答案加一。

最后返回答案即可。

时间复杂度 $O(mn \alpha(mn))$，空间复杂度 $O(mn)$。其中 $m$ 和 $n$ 分别是矩阵的行数和列数。

## TypeScript 答案

```ts
function closedIsland(grid: number[][]): number {
    const m = grid.length;
    const n = grid[0].length;
    const uf = new UnionFind(m * n + 1);
    for (let i = 0; i < m; ++i) {
        for (let j = 0; j < n; ++j) {
            if (i === 0 || i === m - 1 || j === 0 || j === n - 1) {
                uf.union(i * n + j, m * n);
            }
            if (grid[i][j] === 0) {
                if (i + 1 < m && grid[i + 1][j] === 0) {
                    uf.union(i * n + j, (i + 1) * n + j);
                }
                if (j + 1 < n && grid[i][j + 1] === 0) {
                    uf.union(i * n + j, i * n + j + 1);
                }
            }
        }
    }
    let ans = 0;
    for (let i = 0; i < m; ++i) {
        for (let j = 0; j < n; j++) {
            if (grid[i][j] === 0 && uf.find(i * n + j) === i * n + j) {
                ++ans;
            }
        }
    }
    return ans;
}

class UnionFind {
    private p: number[];
    private size: number[];

    constructor(n: number) {
        this.p = Array(n)
            .fill(0)
            .map((_, i) => i);
        this.size = Array(n).fill(1);
    }

    find(x: number): number {
        if (this.p[x] !== x) {
            this.p[x] = this.find(this.p[x]);
        }
        return this.p[x];
    }

    union(a: number, b: number): void {
        const [pa, pb] = [this.find(a), this.find(b)];
        if (pa === pb) {
            return;
        }
        if (this.size[pa] > this.size[pb]) {
            this.p[pb] = pa;
            this.size[pa] += this.size[pb];
        } else {
            this.p[pa] = pb;
            this.size[pb] += this.size[pa];
        }
    }
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1254.Number%20of%20Closed%20Islands/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
