# 2481. 分割圆的最少切割次数

几何 · 简单　|　[力扣原题](https://leetcode.cn/problems/minimum-cuts-to-divide-a-circle/)　|　[返回本类目录](../README.md)

## 题目

<p>圆内一个 <strong>有效切割</strong>&nbsp;，符合以下二者之一：</p>

<ul>
    <li>该切割是两个端点在圆上的线段，且该线段经过圆心。</li>
    <li>该切割是一端在圆心另一端在圆上的线段。</li>
</ul>

<p>一些有效和无效的切割如下图所示。</p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/2400-2499/2481.Minimum%20Cuts%20to%20Divide%20a%20Circle/images/alldrawio.png" style="width: 450px; height: 174px;" /></p>

<p>给你一个整数&nbsp;<code>n</code>&nbsp;，请你返回将圆切割成相等的&nbsp;<code>n</code>&nbsp;等分的&nbsp;<strong>最少</strong>&nbsp;切割次数。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/2400-2499/2481.Minimum%20Cuts%20to%20Divide%20a%20Circle/images/11drawio.png" style="width: 200px; height: 200px;" /></p>

<pre>
<b>输入：</b>n = 4
<b>输出：</b>2
<b>解释：</b>
上图展示了切割圆 2 次，得到四等分。
</pre>

<p><strong>示例 2：</strong></p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/2400-2499/2481.Minimum%20Cuts%20to%20Divide%20a%20Circle/images/22drawio.png" style="width: 200px; height: 201px;" /></p>

<pre>
<b>输入：</b>n = 3
<b>输出：</b>3
<strong>解释：</strong>
最少需要切割 3 次，将圆切成三等分。
少于 3 次切割无法将圆切成大小相等面积相同的 3 等分。
同时可以观察到，第一次切割无法将圆切割开。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 100</code></li>
</ul>

## 解题思路

**分类讨论**

一刀是一条过圆心的直径方向。一块扇形不需要切割； $n$ 为奇数时没有两条半径共线，需要 $n$ 刀； $n$ 为偶数时可两两共线，只需 $n/2$ 刀。按奇偶分类即可。

## 解题过程

- 当 $n=1$ 时，不需要切割，即切割次数为 $0$；
- 当 $n$ 为奇数时，不存在共线的情况，最少需要 $n$ 次切割；
- 当 $n$ 为偶数时，可以两两共线，最少需要 $\frac{n}{2}$ 次切割。

综上，可以得到：

$$
\textit{ans} = \begin{cases}
n, & n \gt 1 \text{ 且 } n \text{ 为奇数} \\
\frac{n}{2}, & n \text{ 为其它} \\
\end{cases}
$$

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function numberOfCuts(n: number): number {
    return n > 1 && n & 1 ? n : n >> 1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2400-2499/2481.Minimum%20Cuts%20to%20Divide%20a%20Circle/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
