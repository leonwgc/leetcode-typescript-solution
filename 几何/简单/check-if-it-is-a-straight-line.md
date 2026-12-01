# 1232. 缀点成线

几何 · 简单　|　[力扣原题](https://leetcode.cn/problems/check-if-it-is-a-straight-line/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个整数数组&nbsp;<code>coordinates</code>&nbsp;，其中&nbsp;<code>coordinates[i] = [x, y]</code>&nbsp;，<meta charset="UTF-8" />&nbsp;<code>[x, y]</code>&nbsp;表示横坐标为 <code>x</code>、纵坐标为 <code>y</code>&nbsp;的点。请你来判断，这些点是否在该坐标系中属于同一条直线上。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1200-1299/1232.Check%20If%20It%20Is%20a%20Straight%20Line/images/untitled-diagram-2.jpg" /></p>

<pre>
<strong>输入：</strong>coordinates = [[1,2],[2,3],[3,4],[4,5],[5,6],[6,7]]
<strong>输出：</strong>true
</pre>

<p><strong class="example">示例 2：</strong></p>

<p><strong><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/1200-1299/1232.Check%20If%20It%20Is%20a%20Straight%20Line/images/untitled-diagram-1.jpg" /></strong></p>

<pre>
<strong>输入：</strong>coordinates = [[1,1],[2,2],[3,4],[4,5],[5,6],[7,7]]
<strong>输出：</strong>false
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;=&nbsp;coordinates.length &lt;= 1000</code></li>
    <li><code>coordinates[i].length == 2</code></li>
    <li><code>-10<sup>4</sup> &lt;=&nbsp;coordinates[i][0],&nbsp;coordinates[i][1] &lt;= 10<sup>4</sup></code></li>
    <li><code>coordinates</code>&nbsp;中不含重复的点</li>
</ul>

## 解题思路

**几何与叉积**

使用前两个点确定方向。共线的向量叉积为零，对竖直线也适用。

## 解题过程

取每个点到首点的偏移，交叉相乘比较两个乘积。遇到不相等时即可判断不共线。

## TypeScript 答案

```ts
function checkStraightLine(coordinates: number[][]): boolean {
    const [[x, y], [u, v]] = coordinates;
    return coordinates.every(([a, b]) => (a - x) * (v - y) === (b - y) * (u - x));
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1200-1299/1232.Check%20If%20It%20Is%20a%20Straight%20Line/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
