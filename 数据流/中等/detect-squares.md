# 2013. 检测正方形

数据流 · 中等　|　[力扣原题](https://leetcode.cn/problems/detect-squares/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个在 X-Y 平面上的点构成的数据流。设计一个满足下述要求的算法：</p>

<ul>
    <li><strong>添加</strong> 一个在数据流中的新点到某个数据结构中<strong>。</strong>可以添加 <strong>重复</strong> 的点，并会视作不同的点进行处理。</li>
    <li>给你一个查询点，请你从数据结构中选出三个点，使这三个点和查询点一同构成一个 <strong>面积为正</strong> 的 <strong>轴对齐正方形</strong> ，<strong>统计</strong> 满足该要求的方案数目<strong>。</strong></li>
</ul>

<p><strong>轴对齐正方形</strong> 是一个正方形，除四条边长度相同外，还满足每条边都与 x-轴 或 y-轴 平行或垂直。</p>

<p>实现 <code>DetectSquares</code> 类：</p>

<ul>
    <li><code>DetectSquares()</code> 使用空数据结构初始化对象</li>
    <li><code>void add(int[] point)</code> 向数据结构添加一个新的点 <code>point = [x, y]</code></li>
    <li><code>int count(int[] point)</code> 统计按上述方式与点 <code>point = [x, y]</code> 共同构造 <strong>轴对齐正方形</strong> 的方案数。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/2000-2099/2013.Detect%20Squares/images/image.png" style="width: 869px; height: 504px;" />
<pre>
<strong>输入：</strong>
["DetectSquares", "add", "add", "add", "count", "count", "add", "count"]
[[], [[3, 10]], [[11, 2]], [[3, 2]], [[11, 10]], [[14, 8]], [[11, 2]], [[11, 10]]]
<strong>输出：</strong>
[null, null, null, null, 1, 0, null, 2]

<strong>解释：</strong>
DetectSquares detectSquares = new DetectSquares();
detectSquares.add([3, 10]);
detectSquares.add([11, 2]);
detectSquares.add([3, 2]);
detectSquares.count([11, 10]); // 返回 1 。你可以选择：
// - 第一个，第二个，和第三个点
detectSquares.count([14, 8]); // 返回 0 。查询点无法与数据结构中的这些点构成正方形。
detectSquares.add([11, 2]); // 允许添加重复的点。
detectSquares.count([11, 10]); // 返回 2 。你可以选择：
// - 第一个，第二个，和第三个点
// - 第一个，第三个，和第四个点
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>point.length == 2</code></li>
    <li><code>0 &lt;= x, y &lt;= 1000</code></li>
    <li>调用&nbsp;<code>add</code> 和 <code>count</code> 的 <strong>总次数</strong> 最多为 <code>5000</code></li>
</ul>

## 解题思路

**对角点枚举**

与查询点同一水平线的另一个点可决定正方形边长。竖直方向分别向上和向下检查另外两个顶点。

## 解题过程

每一行用映射维护横坐标出现次数。枚举同一行的另一横坐标，将三个顶点的频数相乘累加，忽略长度为零的边。

## TypeScript 答案

```ts
class DetectSquares {
    private rows = new Map<number, Map<number, number>>();
    add([x, y]: number[]): void {
        if (!this.rows.has(y)) this.rows.set(y, new Map());
        const row = this.rows.get(y)!;
        row.set(x, (row.get(x) ?? 0) + 1);
    }
    count([x, y]: number[]): number {
        let ans = 0;
        for (const [u, n] of this.rows.get(y) ?? []) {
            if (x === u) continue;
            for (const v of [y + u - x, y - u + x]) {
                const row = this.rows.get(v);
                ans += n * (row?.get(x) ?? 0) * (row?.get(u) ?? 0);
            }
        }
        return ans;
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2000-2099/2013.Detect%20Squares/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
