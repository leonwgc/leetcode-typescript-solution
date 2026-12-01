# 3625. 统计梯形的数目 II

几何 · 困难　|　[力扣原题](https://leetcode.cn/problems/count-number-of-trapezoids-ii/)　|　[返回本类目录](../README.md)

## 题目

<p data-end="189" data-start="146">给你一个二维整数数组 <code>points</code>，其中 <code>points[i] = [x<sub>i</sub>, y<sub>i</sub>]</code> 表示第 <code>i</code> 个点在笛卡尔平面上的坐标。</p>

<p data-end="189" data-start="146">返回可以从 <code>points</code> 中任意选择四个不同点组成的梯形的数量。</p>

<p data-end="579" data-start="405"><strong>梯形</strong> 是一种凸四边形，具有&nbsp;<strong data-end="496" data-start="475">至少一对&nbsp;</strong>平行边。两条直线平行当且仅当它们的斜率相同。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">points = [[-3,2],[3,0],[2,3],[3,2],[2,-3]]</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3600-3699/3625.Count%20Number%20of%20Trapezoids%20II/images/desmos-graph-4.png" style="width: 250px; height: 250px;" /> <img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3600-3699/3625.Count%20Number%20of%20Trapezoids%20II/images/desmos-graph-3.png" style="width: 250px; height: 250px;" /></p>

<p>有两种不同方式选择四个点组成一个梯形：</p>

<ul>
    <li>点 <code>[-3,2], [2,3], [3,2], [2,-3]</code> 组成一个梯形。</li>
    <li>点 <code>[2,3], [3,2], [3,0], [2,-3]</code> 组成另一个梯形。</li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">points = [[0,0],[1,0],[0,1],[2,1]]</span></p>

<p><strong>输出：</strong> <span class="example-io">1</span></p>

<p><strong>解释：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3600-3699/3625.Count%20Number%20of%20Trapezoids%20II/images/desmos-graph-5.png" style="width: 250px; height: 250px;" /></p>

<p>只有一种方式可以组成一个梯形。</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>4 &lt;= points.length &lt;= 500</code></li>
    <li><code>–1000 &lt;= x<sub>i</sub>, y<sub>i</sub> &lt;= 1000</code></li>
    <li>所有点两两不同。</li>
</ul>

## 解题思路

**哈希表 + 枚举**

一般梯形由两对平行但长度不同的边确定， $n\le 500$，枚举四点为 $O(n^4)$，而枚举点对为 $O(n^2)$ 可接受。

同一直线由斜率 $k$ 与截距 $b$ 标识。斜率相同、截距不同的线段两两可组成梯形；平行四边形的两组对边会被各计一次，须再减去。

平行四边形的对角线中点重合。用 $\textit{cnt1}[k][b]$ 统计点对所在直线，用 $\textit{cnt2}[p][k]$ 统计中点与斜率。对同一 $k$ 下不同 $b$ 的计数两两相乘累加，再对同一中点下不同斜率的计数两两相乘从答案中扣除。

## 解题过程

我们可以把所有点两两组合，计算出每一对点所对应的直线的斜率和截距，并使用哈希表进行记录，计算斜率相同且截距不同的直线两两组合得到的数量之和。注意，对于平行四边形，我们在上述计算中会被重复计算两次，因此我们需要将其减去。

平行四边形的对角线中点重合，因此我们同样把所有点两两组合，计算出每一对点的中点坐标和斜率，并使用哈希表进行记录，计算斜率相同且中点坐标相同的点对两两组合得到的数量之和。

具体地，我们使用两个哈希表 $\textit{cnt1}$ 和 $\textit{cnt2}$ 分别记录以下信息：

- 其中 $\textit{cnt1}$ 记录斜率 $k$ 和截距 $b$ 出现的次数，键为斜率 $k$，值为另一个哈希表，记录截距 $b$ 出现的次数；
- 其中 $\textit{cnt2}$ 记录点对的中点坐标和斜率 $k$ 出现的次数，键为点对的中点坐标 $p$，值为另一个哈希表，记录斜率 $k$ 出现的次数。

对于点对 $(x_1, y_1)$ 和 $(x_2, y_2)$，我们记 $dx = x_2 - x_1$，并且 $dy = y_2 - y_1$。如果 $dx = 0$，则说明两点在同一条垂直线上，我们记斜率 $k = +\infty$，截距 $b = x_1$；否则斜率 $k = \frac{dy}{dx}$，截距 $b = \frac{y_1 \cdot dx - x_1 \cdot dy}{dx}$。点对的中点坐标 $p$ 可以表示为 $p = (x_1 + x_2 + 2000) \cdot 4001 + (y_1 + y_2 + 2000)$。加上偏移量是为了避免负数。两个平移后的和都落在 $[0, 4000]$，因此步长必须是 $4001$；步长取 $4000$ 时， $(s_x, 4000)$ 与 $(s_x + 1, 0)$ 会得到同一个键。

接下来，我们遍历所有点对，计算出对应的斜率 $k$、截距 $b$ 和中点坐标 $p$，并更新哈希表 $\textit{cnt1}$ 和 $\textit{cnt2}$。

然后，我们遍历哈希表 $\textit{cnt1}$，对于每一个斜率 $k$，我们计算所有截距 $b$ 出现次数的两两组合之和，并累加到答案中。最后，我们遍历哈希表 $\textit{cnt2}$，对于每一个中点坐标 $p$，我们计算所有斜率 $k$ 出现次数的两两组合之和，并从答案中减去。

时间复杂度 $O(n^2)$，空间复杂度 $O(n^2)$。其中 $n$ 是点的数量。

## TypeScript 答案

```ts
function countTrapezoids(points: number[][]): number {
    const n = points.length;

    const cnt1: Map<number, Map<number, number>> = new Map();
    const cnt2: Map<number, Map<number, number>> = new Map();

    for (let i = 0; i < n; i++) {
        const [x1, y1] = points[i];
        for (let j = 0; j < i; j++) {
            const [x2, y2] = points[j];
            const [dx, dy] = [x2 - x1, y2 - y1];

            const k = dx === 0 ? 1e9 : dy / dx;
            const b = dx === 0 ? x1 : (y1 * dx - x1 * dy) / dx;

            if (!cnt1.has(k)) {
                cnt1.set(k, new Map());
            }
            const mapB = cnt1.get(k)!;
            mapB.set(b, (mapB.get(b) || 0) + 1);

            const p = (x1 + x2 + 2000) * 4001 + (y1 + y2 + 2000);

            if (!cnt2.has(p)) {
                cnt2.set(p, new Map());
            }
            const mapK = cnt2.get(p)!;
            mapK.set(k, (mapK.get(k) || 0) + 1);
        }
    }

    let ans = 0;
    for (const e of cnt1.values()) {
        let s = 0;
        for (const t of e.values()) {
            ans += s * t;
            s += t;
        }
    }
    for (const e of cnt2.values()) {
        let s = 0;
        for (const t of e.values()) {
            ans -= s * t;
            s += t;
        }
    }

    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3600-3699/3625.Count%20Number%20of%20Trapezoids%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
