# LCP 54. 夺回据点

双连通分量 · 困难　|　[力扣原题](https://leetcode.cn/problems/s5kipK/)　|　[返回本类目录](../README.md)

## 题目

欢迎各位勇者来到力扣城，本次试炼主题为「夺回据点」。

魔物了占领若干据点，这些据点被若干条道路相连接，`roads[i] = [x, y]` 表示编号 `x`、`y` 的两个据点通过一条道路连接。

现在勇者要将按照以下原则将这些据点逐一夺回：

- 在开始的时候，勇者可以花费资源先夺回一些据点，初始夺回第 `j` 个据点所需消耗的资源数量为 `cost[j]`

- 接下来，勇者在不消耗资源情况下，每次可以夺回**一个**和「已夺回据点」相连接的魔物据点，并对其进行夺回

> 注：为了防止魔物暴动，勇者在每一次夺回据点后（包括花费资源夺回据点后），需要保证剩余的所有魔物据点之间是相连通的（不经过「已夺回据点」）。

请返回勇者夺回所有据点需要消耗的最少资源数量。

**注意：**

- 输入保证初始所有据点都是连通的，且不存在重边和自环

**示例 1：**

> 输入：
> `cost = [1,2,3,4,5,6]` >`roads = [[0,1],[0,2],[1,3],[2,3],[1,2],[2,4],[2,5]]`
>
> 输出：`6`
>
> 解释：
> 勇者消耗资源 `6` 夺回据点 `0` 和 `4`，魔物据点 `1、2、3、5` 相连通；
> 第一次夺回据点 `1`，魔物据点 `2、3、5` 相连通；
> 第二次夺回据点 `3`，魔物据点 `2、5` 相连通；
> 第三次夺回据点 `2`，剩余魔物据点 `5`；
> 第四次夺回据点 `5`，无剩余魔物据点；
> 因此最少需要消耗资源为 `6`，可占领所有据点。
> ![image.png](https://fastly.jsdelivr.net/gh/doocs/leetcode@main/lcp/LCP%2054.%20%E5%A4%BA%E5%9B%9E%E6%8D%AE%E7%82%B9/images/1648706944-KJstUN-image.png){:height=170px}

**示例 2：**

> 输入：
> `cost = [3,2,1,4]` >`roads = [[0,2],[2,3],[3,1]]`
>
> 输出：`2`
>
> 解释：
> 勇者消耗资源 `2` 夺回据点 `1`，魔物据点 `0、2、3` 相连通；
> 第一次夺回据点 `3`，魔物据点 `2、0` 相连通；
> 第二次夺回据点 `2`，剩余魔物据点 `0`；
> 第三次夺回据点 `0`，无剩余魔物据点；
> 因此最少需要消耗资源为 `2`，可占领所有据点。
> ![image.png](https://fastly.jsdelivr.net/gh/doocs/leetcode@main/lcp/LCP%2054.%20%E5%A4%BA%E5%9B%9E%E6%8D%AE%E7%82%B9/images/1648707186-LJRwzU-image.png){:height=60px}

**提示：**

- `1 <= roads.length, cost.length <= 10^5`
- `0 <= roads[i][0], roads[i][1] < cost.length`
- `1 <= cost[i] <= 10^9`

## 解题思路

**点双连通分量与割点**

把图分解为点双连通块。若只有一块，从最便宜的点开始即可。否则在块与割点形成的树上，每个叶块除最后收复的那一块外，都需要从一个非割点起步。

## 解题过程

迭代 Tarjan 搜索维护发现序、可回溯的最早发现序以及边栈。在子树无法越过父节点时弹出一个点双连通块。只保留恰含一个割点的块，取各块最便宜非割点费用之和，减去其中最大的一份。

## TypeScript 答案

```ts
function minimumCost(cost: number[], roads: number[][]): number {
    const n = cost.length;
    if (n === 1) return cost[0];
    const adj: number[][] = Array.from({ length: n }, () => []);
    roads.forEach(([a, b], i) => {
        adj[a].push(i);
        adj[b].push(i);
    });
    const time = Array<number>(n).fill(0),
        low = Array<number>(n).fill(0),
        parentEdge = Array<number>(n).fill(-1),
        cursor = Array<number>(n).fill(0),
        children = Array<number>(n).fill(0),
        cut = Array<boolean>(n).fill(false),
        stack = [0],
        pending: number[] = [],
        blocks: number[][] = [];
    let clock = 1;
    time[0] = low[0] = 1;
    while (stack.length) {
        const u = stack[stack.length - 1];
        if (cursor[u] < adj[u].length) {
            const edge = adj[u][cursor[u]++];
            if (edge === parentEdge[u]) continue;
            const [a, b] = roads[edge],
                v = u === a ? b : a;
            if (!time[v]) {
                children[u]++;
                parentEdge[v] = edge;
                pending.push(edge);
                time[v] = low[v] = ++clock;
                stack.push(v);
            } else if (time[v] < time[u]) {
                low[u] = Math.min(low[u], time[v]);
                pending.push(edge);
            }
            continue;
        }
        stack.pop();
        const edge = parentEdge[u];
        if (edge < 0) {
            cut[u] = children[u] > 1;
            continue;
        }
        const p = stack[stack.length - 1];
        low[p] = Math.min(low[p], low[u]);
        if (low[u] >= time[p]) {
            if (parentEdge[p] >= 0) cut[p] = true;
            const vertices = new Set<number>();
            let last: number;
            do {
                last = pending.pop()!;
                for (const v of roads[last]) vertices.add(v);
            } while (last !== edge);
            blocks.push([...vertices]);
        }
    }
    if (blocks.length === 1) return cost.reduce((v, x) => Math.min(v, x), Infinity);
    let total = 0,
        largest = 0;
    for (const block of blocks) {
        let cuts = 0,
            cheapest = Infinity;
        for (const v of block) {
            if (cut[v]) cuts++;
            else cheapest = Math.min(cheapest, cost[v]);
        }
        if (cuts === 1) {
            total += cheapest;
            largest = Math.max(largest, cheapest);
        }
    }
    return total - largest;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcp/LCP%2054.%20%E5%A4%BA%E5%9B%9E%E6%8D%AE%E7%82%B9/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
