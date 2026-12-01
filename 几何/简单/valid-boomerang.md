# 1037. 有效的回旋镖

几何 · 简单　|　[力扣原题](https://leetcode.cn/problems/valid-boomerang/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个数组<meta charset="UTF-8" />&nbsp;<code>points</code>&nbsp;，其中<meta charset="UTF-8" />&nbsp;<code>points[i] = [x<sub>i</sub>, y<sub>i</sub>]</code>&nbsp;表示 <strong>X-Y</strong> 平面上的一个点，<em>如果这些点构成一个&nbsp;</em><strong>回旋镖</strong>&nbsp;则返回&nbsp;<code>true</code>&nbsp;。</p>

<p><strong>回旋镖</strong>&nbsp;定义为一组三个点，这些点&nbsp;<strong>各不相同</strong>&nbsp;且&nbsp;<strong>不在一条直线上</strong>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>points = [[1,1],[2,3],[3,2]]
<strong>输出：</strong>true
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>points = [[1,1],[2,2],[3,3]]
<strong>输出：</strong>false</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>
<meta charset="UTF-8" />

<ul>
    <li><code>points.length == 3</code></li>
    <li><code>points[i].length == 2</code></li>
    <li><code>0 &lt;= x<sub>i</sub>, y<sub>i</sub>&nbsp;&lt;= 100</code></li>
</ul>

## 解题思路

**斜率比较**

三点构成回旋镖当且仅当互不重合且不共线。斜率相减会遇到竖直边与浮点误差。

两段斜率不等写成叉积 $(y_2-y_1)(x_3-x_2)\neq(y_3-y_2)(x_2-x_1)$，竖直边与重合点都包含在该式中。

对三个坐标做一次乘法比较即可。

## 解题过程

设三点分别为 $(x_1,y_1)$, $(x_2,y_2)$, $(x_3,y_3)$。两点之间斜率计算公式为 $\frac{y_2-y_1}{x_2-x_1}$。

要使得三点不共线，需要满足 $\frac{y_2-y_1}{x_2-x_1}\neq\frac{y_3-y_2}{x_3-x_2}$，我们将式子变形得到 $(y_2-y_1)\cdot(x_3-x_2) \neq (y_3-y_2)\cdot(x_2-x_1)$。

注意：

1. 当两点之间斜率不存在，即 $x_1=x_2$，上述变式仍然成立；
2. 若斜率除法运算比较存在精度问题，同样可以变换为乘法。

时间复杂度 $O(1)$。

## TypeScript 答案

```ts
function isBoomerang(points: number[][]): boolean {
    const [x1, y1] = points[0];
    const [x2, y2] = points[1];
    const [x3, y3] = points[2];
    return (x1 - x2) * (y2 - y3) !== (x2 - x3) * (y1 - y2);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1037.Valid%20Boomerang/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
