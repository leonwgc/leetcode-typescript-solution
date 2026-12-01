# 497. 非重叠矩形中的随机点

水塘抽样 · 中等　|　[力扣原题](https://leetcode.cn/problems/random-point-in-non-overlapping-rectangles/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个由非重叠的轴对齐矩形的数组 <code>rects</code> ，其中 <code>rects[i] = [ai, bi, xi, yi]</code> 表示 <code>(ai, bi)</code> 是第 <code>i</code> 个矩形的左下角点，<code>(xi, yi)</code> 是第 <code>i</code> 个矩形的右上角点。设计一个算法来随机挑选一个被某一矩形覆盖的整数点。矩形周长上的点也算做是被矩形覆盖。所有满足要求的点必须等概率被返回。</p>

<p>在给定的矩形覆盖的空间内的任何整数点都有可能被返回。</p>

<p><strong>请注意&nbsp;</strong>，整数点是具有整数坐标的点。</p>

<p>实现&nbsp;<code>Solution</code>&nbsp;类:</p>

<ul>
    <li><code>Solution(int[][] rects)</code>&nbsp;用给定的矩形数组&nbsp;<code>rects</code> 初始化对象。</li>
    <li><code>int[] pick()</code>&nbsp;返回一个随机的整数点 <code>[u, v]</code> 在给定的矩形所覆盖的空间内。</li>
</ul>

<ol>
</ol>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0400-0499/0497.Random%20Point%20in%20Non-overlapping%20Rectangles/images/lc-pickrandomrec.jpg" style="height: 539px; width: 419px;" /></p>

<pre>
<strong>输入:
</strong>["Solution", "pick", "pick", "pick", "pick", "pick"]
[[[[-2, -2, 1, 1], [2, 2, 4, 6]]], [], [], [], [], []]
<strong>输出:
</strong>[null, [1, -2], [1, -1], [-1, -2], [-2, -2], [0, 0]]

<strong>解释：</strong>
Solution solution = new Solution([[-2, -2, 1, 1], [2, 2, 4, 6]]);
solution.pick(); // 返回 [1, -2]
solution.pick(); // 返回 [1, -1]
solution.pick(); // 返回 [-1, -2]
solution.pick(); // 返回 [-2, -2]
solution.pick(); // 返回 [0, 0]</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= rects.length &lt;= 100</code></li>
    <li><code>rects[i].length == 4</code></li>
    <li><code>-10<sup>9</sup>&nbsp;&lt;= a<sub>i</sub>&nbsp;&lt; x<sub>i</sub>&nbsp;&lt;= 10<sup>9</sup></code></li>
    <li><code>-10<sup>9</sup>&nbsp;&lt;= b<sub>i</sub>&nbsp;&lt; y<sub>i</sub>&nbsp;&lt;= 10<sup>9</sup></code></li>
    <li><code>x<sub>i</sub>&nbsp;- a<sub>i</sub>&nbsp;&lt;= 2000</code></li>
    <li><code>y<sub>i</sub>&nbsp;- b<sub>i</sub>&nbsp;&lt;= 2000</code></li>
    <li>所有的矩形不重叠。</li>
    <li><code>pick</code> 最多被调用&nbsp;<code>10<sup>4</sup></code>&nbsp;次。</li>
</ul>

## 解题思路

**按点数加权采样**

不重叠矩形中的格点可以连续编号，矩形权重须把边界两端都计入。

## 解题过程

对矩形格点数求前缀和，抽取一个全局票号并二分定位矩形。将局部偏移按宽度取模和整除还原坐标。

## TypeScript 答案

```ts
class Solution {
    private ends: number[] = [];
    constructor(private rects: number[][]) {
        let n = 0;
        for (const [x, y, u, v] of rects) this.ends.push((n += (u - x + 1) * (v - y + 1)));
    }
    pick(): number[] {
        const ticket = Math.floor(Math.random() * this.ends[this.ends.length - 1]);
        let l = 0,
            r = this.ends.length - 1;
        while (l < r) {
            const m = (l + r) >> 1;
            if (this.ends[m] > ticket) r = m;
            else l = m + 1;
        }
        const [x, y, u] = this.rects[l],
            offset = ticket - (this.ends[l - 1] ?? 0),
            width = u - x + 1;
        return [x + (offset % width), y + Math.floor(offset / width)];
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0497.Random%20Point%20in%20Non-overlapping%20Rectangles/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
