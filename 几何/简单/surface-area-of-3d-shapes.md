# 892. 三维形体的表面积

几何 · 简单　|　[力扣原题](https://leetcode.cn/problems/surface-area-of-3d-shapes/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个 <code>n * n</code> 的网格&nbsp;<code>grid</code> ，上面放置着一些&nbsp;<code>1 x 1 x 1</code>&nbsp;的正方体。每个值&nbsp;<code>v = grid[i][j]</code>&nbsp;表示&nbsp;<code>v</code>&nbsp;个正方体叠放在对应单元格&nbsp;<code>(i, j)</code>&nbsp;上。</p>

<p>放置好正方体后，任何直接相邻的正方体都会互相粘在一起，形成一些不规则的三维形体。</p>

<p>请你返回最终这些形体的总表面积。</p>

<p><strong>注意：</strong>每个形体的底面也需要计入表面积中。</p>

<p>&nbsp;</p>

<ul>
</ul>

<p><strong>示例 1：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0892.Surface%20Area%20of%203D%20Shapes/images/tmp-grid2.jpg" style="height: 80px; width: 80px;" />
<pre>
<strong>输入：</strong>grid = [[1,2],[3,4]]
<strong>输出：</strong>34
</pre>

<p><strong>示例 2：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0892.Surface%20Area%20of%203D%20Shapes/images/tmp-grid4.jpg" style="height: 100px; width: 100px;" />
<pre>
<strong>输入：</strong>grid = [[1,1,1],[1,0,1],[1,1,1]]
<strong>输出：</strong>32
</pre>

<p><strong>示例 3：</strong></p>
<img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0800-0899/0892.Surface%20Area%20of%203D%20Shapes/images/tmp-grid5.jpg" style="height: 100px; width: 100px;" />
<pre>
<strong>输入：</strong>grid = [[2,2,2],[2,1,2],[2,2,2]]
<strong>输出：</strong>46
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == grid.length</code></li>
    <li><code>n == grid[i].length</code></li>
    <li><code>1 &lt;= n &lt;= 50</code></li>
    <li><code>0 &lt;= grid[i][j] &lt;= 50</code></li>
</ul>

## 解题思路

**相邻面相消**

每堆非空方块贡献顶面和底面，侧面只有高于相邻柱子的部分会暴露。

## 解题过程

对每格加上两个水平面，再比较四个方向的高度。网格外高度视为零，每个方向只计正高度差。

## TypeScript 答案

```ts
function surfaceArea(grid: number[][]): number {
    let area = 0;
    for (let i = 0; i < grid.length; i++)
        for (let j = 0; j < grid[i].length; j++) {
            const h = grid[i][j];
            if (h === 0) continue;
            area += 2;
            for (const [a, b] of [
                [1, 0],
                [-1, 0],
                [0, 1],
                [0, -1],
            ])
                area += Math.max(0, h - (grid[i + a]?.[j + b] ?? 0));
        }
    return area;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0800-0899/0892.Surface%20Area%20of%203D%20Shapes/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
