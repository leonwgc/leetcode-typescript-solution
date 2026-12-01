# 850. 矩形面积 II

扫描线 · 困难　|　[力扣原题](https://leetcode.cn/problems/rectangle-area-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个轴对齐的二维数组&nbsp;<code>rectangles</code>&nbsp;。 对于&nbsp;<code>rectangle[i] = [x1, y1, x2, y2]</code>，其中&nbsp;<code>(x<sub>i1</sub>, y<sub>i1</sub>)</code>&nbsp;是该矩形 <strong>左下角</strong> 的坐标，<meta charset="UTF-8" />&nbsp;<code>(x<sub>i2</sub>, y<sub>i2</sub>)</code>&nbsp;是该矩形&nbsp;<strong>右上角</strong> 的坐标。</p>

<p>计算平面中所有&nbsp;<code>rectangles</code>&nbsp;所覆盖的 <strong>总面积 </strong>。任何被两个或多个矩形覆盖的区域应只计算 <strong>一次</strong> 。</p>

<p>返回<em> <strong>总面积</strong> </em>。因为答案可能太大，返回<meta charset="UTF-8" />&nbsp;<code>10<sup>9</sup>&nbsp;+ 7</code> 的&nbsp;<strong>模</strong>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0850.Rectangle%20Area%20II/images/rectangle_area_ii_pic.png" style="height: 360px; width: 480px;" /></p>

<pre>
<strong>输入：</strong>rectangles = [[0,0,2,2],[1,0,2,3],[1,0,3,1]]
<strong>输出：</strong>6
<strong>解释：</strong>如图所示，三个矩形覆盖了总面积为 6 的区域。
从(1,1)到(2,2)，绿色矩形和红色矩形重叠。
从(1,0)到(2,3)，三个矩形都重叠。
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>rectangles = [[0,0,1000000000,1000000000]]
<strong>输出：</strong>49
<strong>解释：</strong>答案是 10<sup>18</sup> 对 (10<sup>9</sup> + 7) 取模的结果， 即 49 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= rectangles.length &lt;= 200</code></li>
    <li><code>rectanges[i].length = 4</code><meta charset="UTF-8" /></li>
    <li><code>0 &lt;= x<sub>i1</sub>, y<sub>i1</sub>, x<sub>i2</sub>, y<sub>i2</sub>&nbsp;&lt;= 10<sup>9</sup></code></li>
    <li><code>x<sub>i1&nbsp;</sub>&lt;= x<sub>i2</sub></code></li>
    <li><code>y<sub>i1&nbsp;</sub>&lt;= y<sub>i2</sub></code></li>
    <li>所有矩阵面积不为 0。</li>
</ul>

## 解题思路

**扫描线与区间并**

把所有矩形的横坐标作为切分点。两个相邻切分点之间覆盖状态不变，条带面积等于宽乘以纵区间并长。

## 解题过程

找出覆盖每个条带的矩形，将其纵区间按起点排序并合并。用 BigInt 累加面积并取模，避免大坐标乘法丢失精度。

## TypeScript 答案

```ts
function rectangleArea(rectangles: number[][]): number {
    const xs = [...new Set(rectangles.flatMap(([x, , u]) => [x, u]))].sort((a, b) => a - b);
    let area = 0n;
    for (let i = 1; i < xs.length; i++) {
        const l = xs[i - 1],
            r = xs[i];
        const spans = rectangles
            .filter(([x, , u]) => x <= l && u >= r)
            .map(([, y, , v]) => [y, v])
            .sort((a, b) => a[0] - b[0]);
        let end = -Infinity,
            height = 0;
        for (const [y, v] of spans) {
            height += Math.max(0, v - Math.max(y, end));
            end = Math.max(end, v);
        }
        area += BigInt(r - l) * BigInt(height);
    }
    return Number(area % 1000000007n);
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0850.Rectangle%20Area%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
