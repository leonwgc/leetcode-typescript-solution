# 3009. 折线图上的最大交点数量

扫描线 · 困难 · 会员题　|　[力扣原题](https://leetcode.cn/problems/maximum-number-of-intersections-on-the-chart/)　|　[返回本类目录](../README.md)

## 题目

<p>有一条由 <code>n</code> 个点连接而成的折线图。给定一个 <strong>下标从 1 开始&nbsp;</strong>的整数数组 <code>y</code>，第&nbsp;<code>k</code>&nbsp;个点的坐标是 <code>(k, y[k])</code>。图中没有水平线，即没有两个相邻的点有相同的 y 坐标。</p>

<p>假设在图中任意画一条无限长的水平线。请返回这条水平线与折线相交的最多交点数。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>
<strong><a href="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3000-3099/3009.Maximum%20Number%20of%20Intersections%20on%20the%20Chart/images/20231208-020549.jpeg"><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3000-3099/3009.Maximum%20Number%20of%20Intersections%20on%20the%20Chart/images/20231208-020549.jpeg" style="padding: 10px; background: rgb(255, 255, 255); border-radius: 0.5rem; height: 217px; width: 600px;" /></a></strong>

<pre>
<b>输入：</b>y = [1,2,1,2,1,3,2]
<b>输出：</b>5
<b>解释：</b>如上图所示，水平线 y = 1.5 与折线相交了 5 次（用红叉表示）。水平线 y = 2 与折线相交了 4 次（用红叉表示）。可以证明没有其他水平线可以与折线有超过 5 个点相交。因此，答案是 5。
</pre>

<p><strong class="example">示例 2：</strong></p>
<strong><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/3000-3099/3009.Maximum%20Number%20of%20Intersections%20on%20the%20Chart/images/20231208-020557.jpeg" style="padding: 10px; background: rgb(255, 255, 255); border-radius: 0.5rem; width: 400px; height: 404px;" /></strong>

<pre>
<b>输入：</b>y = [2,1,3,4,5]
<b>输出：</b>2
<b>解释：</b>如上图所示，水平线 y=1.5 与折线相交了 2 次（用红叉表示）。水平线 y=2 与折线相交了 2 次（用红叉表示）。可以证明没有其他水平线可以与折线有超过 2 个点相交。因此，答案是 2。
</pre>

<p>&nbsp;</p>

<p><b>提示：</b></p>

<ul>
    <li><code>2 &lt;= y.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= y[i] &lt;= 10<sup>9</sup></code></li>
    <li>对于范围&nbsp;<code>[1, n - 1]</code> 内的所有&nbsp;<code>i</code>，都有 <code>y[i] != y[i + 1]</code></li>
</ul>

## 解题思路

**扫描线与半开区间**

相邻线段共享顶点，应给每段分配其起点并排除终点，最后一个终点例外。这样恰好经过顶点时也只计一个交点。

## 解题过程

高度加倍，把整数高度和相邻高度之间的位置放在同一坐标轴。对每段可计入的离散闭区间做差分，再按高度扫描求最大前缀和。

## TypeScript 答案

```ts
function maxIntersectionCount(y: number[]): number {
    const events = new Map<number, number>();
    function add(i: number, d: number) {
        events.set(i, (events.get(i) ?? 0) + d);
    }
    for (let i = 1; i < y.length; i++) {
        const a = 2 * y[i - 1],
            b = 2 * y[i];
        let lo = Math.min(a, b),
            hi = Math.max(a, b);
        if (i < y.length - 1) {
            if (a < b) hi--;
            else lo++;
        }
        add(lo, 1);
        add(hi + 1, -1);
    }
    let level = 0,
        best = 0;
    for (const [, delta] of [...events].sort((a, b) => a[0] - b[0])) {
        level += delta;
        best = Math.max(best, level);
    }
    return best;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3000-3099/3009.Maximum%20Number%20of%20Intersections%20on%20the%20Chart/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
