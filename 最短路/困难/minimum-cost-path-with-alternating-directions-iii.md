# 4003. 交替方向的最小路径代价 III

最短路 · 困难　|　[力扣原题](https://leetcode.cn/problems/minimum-cost-path-with-alternating-directions-iii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你两个整数 <code>m</code> 和 <code>n</code>，表示一个网格的行数和列数。你的目标是到达单元格 <code>(m - 1, n - 1)</code>。同时给你一个二维整数数组 <code>penalty</code>。</p>

<p>进入单元格 <code>(i, j)</code> 的代价为 <code>(i + 1) * (j + 1)</code>。</p>

<p>你从单元格 <code>(0, 0)</code> 开始，最初需要支付其入口代价。进入 <code>(0, 0)</code> 后执行的行动从 1 开始编号。</p>

<p>在每次行动中，你可以移动到一个&nbsp;<strong>相邻&nbsp;</strong>的单元格，或者在当前单元格等待。如果满足以下条件，则移动遵循奇偶性规则：</p>

<ul>
    <li>在&nbsp;<strong>奇数编号&nbsp;</strong>的行动中，你向&nbsp;<strong>右&nbsp;</strong>或向&nbsp;<strong>下&nbsp;</strong>移动。</li>
    <li>在&nbsp;<strong>偶数编号&nbsp;</strong>的行动中，你向&nbsp;<strong>左&nbsp;</strong>或向&nbsp;<strong>上&nbsp;</strong>移动。</li>
</ul>

<p>行动的代价由以下方式决定：</p>

<ul>
    <li>如果你遵循奇偶性规则移动，只需支付目标单元格的入口代价。</li>
    <li>如果你在&nbsp;<strong>违反&nbsp;</strong>奇偶性规则的方向上移动，支付目标单元格的入口代价加上 <code>penalty[i][j]</code>，其中 <code>(i, j)</code> 是你移动前所在的单元格。</li>
    <li>如果你在单元格 <code>(i, j)</code> 中<strong>等待</strong>，支付 <code>penalty[i][j]</code>。</li>
</ul>

<p>在每次移动或等待之后，行动编号增加 1。因此，无论是否支付了惩罚代价，所需遵循的奇偶性规则在每次行动后都会交替改变。</p>

<p>返回到达 <code>(m - 1, n - 1)</code> 所需的&nbsp;<strong>最小&nbsp;</strong>总代价。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">m = 2, n = 2, penalty = [[5,3],[1,4]]</span></p>

<p><strong>输出：</strong> <span class="example-io">8</span></p>

<p><strong>解释：</strong></p>

<p>最优路径为：</p>

<ul>
    <li>从单元格 <code>(0, 0)</code> 开始，入口代价为 <code>(0 + 1) * (0 + 1) = 1</code>。</li>
    <li><strong>行动 1</strong>：向下移动到单元格 <code>(1, 0)</code>，入口代价为 <code>(1 + 1) * (0 + 1) = 2</code>。</li>
    <li><strong>行动 2</strong>：向右移动到单元格 <code>(1, 1)</code>，入口代价为 <code>(1 + 1) * (1 + 1) = 4</code>，因为违反了偶数奇偶性规则，额外代价为 <code>penalty[1][0] = 1</code>。</li>
</ul>

<p>因此，总代价为 <code>1 + 2 + 4 + 1 = 8</code>。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">m = 2, n = 2, penalty = [[0,7],[3,2]]</span></p>

<p><strong>输出：</strong> <span class="example-io">7</span></p>

<p><strong>解释：</strong></p>

<p>最优路径为：</p>

<ul>
    <li>从单元格 <code>(0, 0)</code> 开始，入口代价为 <code>(0 + 1) * (0 + 1) = 1</code>。</li>
    <li><strong>行动 1</strong>：在单元格 <code>(0, 0)</code> 等待，额外代价为 <code>penalty[0][0] = 0</code>，将奇偶性翻转为偶数。</li>
    <li><strong>行动 2</strong>：向右移动到单元格 <code>(0, 1)</code>，入口代价为 <code>(0 + 1) * (1 + 1) = 2</code>，因为违反了偶数奇偶性规则，额外代价为 <code>penalty[0][0] = 0</code>。</li>
    <li><strong>行动 3</strong>：向下移动到单元格 <code>(1, 1)</code>，入口代价为 <code>(1 + 1) * (1 + 1) = 4</code>。</li>
</ul>

<p>因此，总代价为 <code>1 + 0 + 2 + 0 + 4 = 7</code>。</p>
</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">m = 2, n = 3, penalty = [[8,0,9],[7,4,1]]</span></p>

<p><strong>输出：</strong> <span class="example-io">12</span></p>

<p><strong>解释：</strong></p>

<p>最优路径为：</p>

<ul>
    <li>从单元格 <code>(0, 0)</code> 开始，入口代价为 <code>(0 + 1) * (0 + 1) = 1</code>。</li>
    <li><strong>行动 1</strong>：向右移动到单元格 <code>(0, 1)</code>，入口代价为 <code>(0 + 1) * (1 + 1) = 2</code>。</li>
    <li><strong>行动 2</strong>：向右移动到单元格 <code>(0, 2)</code>，入口代价为 <code>(0 + 1) * (2 + 1) = 3</code>，因为违反了偶数奇偶性规则，额外代价为 <code>penalty[0][1] = 0</code>。</li>
    <li><strong>行动 3</strong>：向下移动到单元格 <code>(1, 2)</code>，入口代价为 <code>(1 + 1) * (2 + 1) = 6</code>。</li>
</ul>

<p>因此，总代价为 <code>1 + 2 + 3 + 0 + 6 = 12</code>。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= m, n &lt;= 10<sup>5</sup></code></li>
    <li><code>2 &lt;= m * n &lt;= 10<sup>5</sup></code></li>
    <li><code>penalty.length == m</code></li>
    <li><code>penalty[i].length == n</code></li>
    <li><code>0 &lt;= penalty[i][j] &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**Dijkstra**

格子上既可移动也可原地等待，下一步的行列奇偶会翻转，且移动代价还取决于方向是否与当前奇偶相符。 $mn\le 10^5$，若只按格子做分层递推，难以同时处理「等待改奇偶」与「方向不匹配时额外罚款」。

把位置与「下一步是奇步还是偶步」合成状态后，等待与四向移动都成为非负权边：等待只付 $\textit{penalty}$ 并翻转奇偶；移动则加上目标格代价，并在方向与当前奇偶不一致时再付一次罚款。

该状态图上的最短路即首次到达终点的最小代价，用 Dijkstra 求解。

## 解题过程

进入格子 $(i, j)$ 的代价为 $(i+1)(j+1)$。行动编号从 $1$ 起：奇数行动应向右或向下，偶数行动应向左或向上；也可在原地等待。不遵循奇偶性规则的移动需额外支付当前格的 $\textit{penalty}$，等待同样支付 $\textit{penalty}$。每次行动后奇偶性翻转。

用状态 $(i, j, k)$ 表示位于 $(i, j)$、下一次行动奇偶性为 $k$（ $k = 1$ 表示奇数行动， $k = 0$ 表示偶数行动）时的最小代价。起点为 $(0, 0, 1)$，初始代价为 $1$。

从当前状态可：

- **等待**：代价增加 $\textit{penalty}[i][j]$，奇偶性翻转；
- **移动**：枚举四个方向，代价增加目标格入口费用；若方向与当前奇偶性不符，再加 $\textit{penalty}[i][j]$，到达新格后奇偶性翻转。

对状态图跑 Dijkstra，首次弹出终点 $(m-1, n-1)$ 即为答案。

时间复杂度 $O(mn \log (mn))$，空间复杂度 $O(mn)$。

## TypeScript 答案

```ts
function minCost(m: number, n: number, penalty: number[][]): number {
    const dist = Array.from({ length: m }, () =>
        Array.from({ length: n }, () => [Infinity, Infinity]),
    );
    dist[0][0][1] = 1;

    const pq = new MinPriorityQueue<number[]>(x => x[0]);
    pq.enqueue([1, 0, 0, 1]);

    const dirs = [
        [-1, 0],
        [0, 1],
        [0, -1],
        [1, 0],
    ];

    while (!pq.isEmpty()) {
        const [d, i, j, k] = pq.dequeue();

        if (i === m - 1 && j === n - 1) {
            return d;
        }
        if (d > dist[i][j][k]) {
            continue;
        }

        const p = penalty[i][j];

        let nd = d + p;
        if (nd < dist[i][j][k ^ 1]) {
            dist[i][j][k ^ 1] = nd;
            pq.enqueue([nd, i, j, k ^ 1]);
        }

        for (let idx = 0; idx < 4; idx++) {
            const [dx, dy] = dirs[idx];
            const x = i + dx;
            const y = j + dy;
            if (0 <= x && x < m && 0 <= y && y < n) {
                nd = d + (x + 1) * (y + 1) + ((idx & 1) ^ k) * p;
                if (nd < dist[x][y][k ^ 1]) {
                    dist[x][y][k ^ 1] = nd;
                    pq.enqueue([nd, x, y, k ^ 1]);
                }
            }
        }
    }

    return -1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/4000-4099/4003.Minimum%20Cost%20Path%20with%20Alternating%20Directions%20III/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
