# 391. 完美矩形

扫描线 · 困难　|　[力扣原题](https://leetcode.cn/problems/perfect-rectangle/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个数组 <code>rectangles</code> ，其中 <code>rectangles[i] = [x<sub>i</sub>, y<sub>i</sub>, a<sub>i</sub>, b<sub>i</sub>]</code> 表示一个坐标轴平行的矩形。这个矩形的左下顶点是 <code>(x<sub>i</sub>, y<sub>i</sub>)</code> ，右上顶点是 <code>(a<sub>i</sub>, b<sub>i</sub>)</code> 。</p>

<p>如果所有矩形一起精确覆盖了某个矩形区域，则返回 <code>true</code> ；否则，返回 <code>false</code> 。</p>
&nbsp;

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0300-0399/0391.Perfect%20Rectangle/images/perectrec1-plane.jpg" style="height: 294px; width: 300px;" />
<pre>
<strong>输入：</strong>rectangles = [[1,1,3,3],[3,1,4,2],[3,2,4,4],[1,3,2,4],[2,3,3,4]]
<strong>输出：</strong>true
<strong>解释：</strong>5 个矩形一起可以精确地覆盖一个矩形区域。
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0300-0399/0391.Perfect%20Rectangle/images/perfectrec2-plane.jpg" style="height: 294px; width: 300px;" />
<pre>
<strong>输入：</strong>rectangles = [[1,1,2,3],[1,3,2,4],[3,1,4,2],[3,2,4,4]]
<strong>输出：</strong>false
<strong>解释：</strong>两个矩形之间有间隔，无法覆盖成一个矩形。</pre>

<p><strong>示例 3：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0300-0399/0391.Perfect%20Rectangle/images/perfecrrec4-plane.jpg" style="height: 294px; width: 300px;" />
<pre>
<strong>输入：</strong>rectangles = [[1,1,3,3],[3,1,4,2],[1,3,2,4],[2,2,4,4]]
<strong>输出：</strong>false
<strong>解释：</strong>因为中间有相交区域，虽然形成了矩形，但不是精确覆盖。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= rectangles.length &lt;= 2 * 10<sup>4</sup></code></li>
    <li><code>rectangles[i].length == 4</code></li>
    <li><code>-10<sup>5</sup> &lt;= x<sub>i</sub> &lt; a<sub>i</sub> &lt;= 10<sup>5</sup></code></li>
    <li><code>-10<sup>5</sup> &lt;= y<sub>i</sub> &lt; b<sub>i</sub> &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**角点奇偶性与面积**

矩形恰好拼满时，内部角点成对抵消，最终仅留下包围矩形的四个角。总面积还必须等于包围矩形面积。

## 解题过程

累计每块面积并维护最小最大横纵坐标。每遇到角点就在集合中切换其存在状态，最后同时检查面积、剩余点个数和四角位置。

## TypeScript 答案

```ts
function isRectangleCover(rectangles: number[][]): boolean {
    let x0 = Infinity,
        y0 = Infinity,
        x1 = -Infinity,
        y1 = -Infinity,
        area = 0;
    const corners = new Set<string>();
    for (const [x, y, u, v] of rectangles) {
        area += (u - x) * (v - y);
        x0 = Math.min(x0, x);
        x1 = Math.max(x1, u);
        y0 = Math.min(y0, y);
        y1 = Math.max(y1, v);
        for (const key of [
            [x, y],
            [x, v],
            [u, y],
            [u, v],
        ].map((p) => p.join(','))) {
            if (corners.has(key)) corners.delete(key);
            else corners.add(key);
        }
    }
    return (
        area === (x1 - x0) * (y1 - y0) &&
        corners.size === 4 &&
        [
            [x0, y0],
            [x0, y1],
            [x1, y0],
            [x1, y1],
        ].every((p) => corners.has(p.join(',')))
    );
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0391.Perfect%20Rectangle/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
