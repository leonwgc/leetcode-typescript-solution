# 963. 最小面积矩形 II

几何 · 中等　|　[力扣原题](https://leetcode.cn/problems/minimum-area-rectangle-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个&nbsp;<strong>X-Y&nbsp;</strong>平面上的点数组 <code>points</code>，其中 <code>points[i] = [x<sub>i</sub>, y<sub>i</sub>]</code>。</p>

<p>返回由这些点形成的任意矩形的最小面积，矩形的边&nbsp;<strong>不一定 </strong>平行于 X 轴和 Y 轴。如果不存在这样的矩形，则返回 <code>0</code>。</p>

<p>答案只需在<code>10<sup>-5</sup></code> 的误差范围内即可被视作正确答案。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0900-0999/0963.Minimum%20Area%20Rectangle%20II/images/1a.png" style="width: 398px; height: 400px;" />
<pre>
<strong>输入：</strong> points = [[1,2],[2,1],[1,0],[0,1]]
<strong>输出：</strong> 2.00000
<strong>解释：</strong> 最小面积矩形由 [1,2]、[2,1]、[1,0]、[0,1] 组成，其面积为 2。
</pre>

<p><strong class="example">示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0900-0999/0963.Minimum%20Area%20Rectangle%20II/images/2.png" style="width: 400px; height: 251px;" />
<pre>
<strong>输入：</strong> points = [[0,1],[2,1],[1,1],[1,0],[2,0]]
<strong>输出：</strong> 1.00000
<strong>解释：</strong> 最小面积矩形由 [1,0]、[1,1]、[2,1]、[2,0] 组成，其面积为 1。
</pre>

<p><strong class="example">示例 3：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0900-0999/0963.Minimum%20Area%20Rectangle%20II/images/3.png" style="width: 383px; height: 400px;" />
<pre>
<strong>输入：</strong> points = [[0,3],[1,2],[3,1],[1,3],[2,1]]
<strong>输出：</strong> 0
<strong>解释：</strong> 无法由这些点组成任何矩形。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= points.length &lt;= 50</code></li>
    <li><code>points[i].length == 2</code></li>
    <li><code>0 &lt;= x<sub>i</sub>, y<sub>i</sub> &lt;= 4 * 10<sup>4</sup></code></li>
    <li>所有给定的点都是&nbsp;<strong>唯一&nbsp;</strong>的。</li>
</ul>

## 解题思路

**哈希表 + 枚举**

求任意方向矩形的最小面积， $n\le 50$，枚举三个顶点即可。以 $p_1$ 为直角顶点时，第四个顶点由两条边的向量和确定。

打包键 $x \times 40001 + y$ 在坐标越出 $[0, 4 \times 10^4]$ 后会与范围内的点重合，两条边的平方和也会超过 $2^{31}-1$。

坐标落在这个正方形内时键是唯一的，平方和放进 64 位整数才不会回绕。

因此第四点要同时落在范围内且键已存在，再用 64 位整数累加两条边的平方，最后开方得到面积。

## 解题过程

我们用哈希表存放所有的点，然后枚举三个点 $p_1 = (x_1, y_1)$, $p_2 = (x_2, y_2)$, $p_3 = (x_3, y_3)$。若 $\overrightarrow{p_1p_2}$ 与 $\overrightarrow{p_1p_3}$ 垂直，第四个顶点为 $(x_4, y_4)=(x_2 - x_1 + x_3, y_2 - y_1 + y_3)$。坐标落在 $[0, 4 \times 10^4]$ 内，打包键 $x \times 40001 + y$ 只在这个正方形里唯一，因此该点要同时落在范围内且键已存在。两条边的平方和可能超过 $2^{31}-1$，用 64 位整数累加后再开方，得到面积并更新答案。

最后，如果找到满足条件的矩形，返回其中面积的最小值。否则，返回 $0$。

时间复杂度 $O(n^3)$，空间复杂度 $O(n)$。其中 $n$ 为数组 $\textit{points}$ 的长度。

## TypeScript 答案

```ts
function minAreaFreeRect(points: number[][]): number {
    const n = points.length;
    const f = (x: number, y: number): number => x * 40001 + y;
    const s: Set<number> = new Set();
    for (const [x, y] of points) {
        s.add(f(x, y));
    }
    let ans = Number.MAX_VALUE;
    for (let i = 0; i < n; ++i) {
        const [x1, y1] = points[i];
        for (let j = 0; j < n; ++j) {
            if (j !== i) {
                const [x2, y2] = points[j];
                for (let k = j + 1; k < n; ++k) {
                    if (k !== i) {
                        const [x3, y3] = points[k];
                        const x4 = x2 - x1 + x3;
                        const y4 = y2 - y1 + y3;
                        if (x4 >= 0 && x4 <= 40000 && y4 >= 0 && y4 <= 40000 && s.has(f(x4, y4))) {
                            if ((x2 - x1) * (x3 - x1) + (y2 - y1) * (y3 - y1) === 0) {
                                const ww = (x2 - x1) * (x2 - x1) + (y2 - y1) * (y2 - y1);
                                const hh = (x3 - x1) * (x3 - x1) + (y3 - y1) * (y3 - y1);
                                ans = Math.min(ans, Math.sqrt(ww * hh));
                            }
                        }
                    }
                }
            }
        }
    }
    return ans === Number.MAX_VALUE ? 0 : ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0900-0999/0963.Minimum%20Area%20Rectangle%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
