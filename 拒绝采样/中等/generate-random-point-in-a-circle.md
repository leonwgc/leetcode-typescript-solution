# 478. 在圆内随机生成点

拒绝采样 · 中等　|　[力扣原题](https://leetcode.cn/problems/generate-random-point-in-a-circle/)　|　[返回本类目录](../README.md)

## 题目

<p>给定圆的半径和圆心的位置，实现函数 <code>randPoint</code> ，在圆中产生均匀随机点。</p>

<p>实现&nbsp;<code>Solution</code>&nbsp;类:</p>

<ul>
    <li><code>Solution(double radius, double x_center, double y_center)</code>&nbsp;用圆的半径&nbsp;<code>radius</code>&nbsp;和圆心的位置<code> (x_center, y_center)</code> 初始化对象</li>
    <li><code>randPoint()</code>&nbsp;返回圆内的一个随机点。圆周上的一点被认为在圆内。答案作为数组返回 <code>[x, y]</code> 。</li>
</ul>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入:
</strong>["Solution","randPoint","randPoint","randPoint"]
[[1.0, 0.0, 0.0], [], [], []]
<strong>输出: </strong>[null, [-0.02493, -0.38077], [0.82314, 0.38945], [0.36572, 0.17248]]
<strong>解释:</strong>
Solution solution = new Solution(1.0, 0.0, 0.0);
solution.randPoint ();//返回[-0.02493，-0.38077]
solution.randPoint ();//返回[0.82314,0.38945]
solution.randPoint ();//返回[0.36572,0.17248]</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;&nbsp;radius &lt;= 10<sup>8</sup></code></li>
    <li><code>-10<sup>7</sup>&nbsp;&lt;= x_center, y_center &lt;= 10<sup>7</sup></code></li>
    <li><code>randPoint</code> 最多被调用&nbsp;<code>3 * 10<sup>4</sup></code>&nbsp;次</li>
</ul>

## 解题思路

**拒绝采样**

在外接正方形里均匀取点，再只保留落在圆内的点，条件分布即为圆盘上的均匀分布。

## 解题过程

分别抽取横纵偏移，若两者的平方和超过半径平方就重新抽样。接受后加回圆心坐标。

## TypeScript 答案

```ts
class Solution {
    constructor(
        private radius: number,
        private xCenter: number,
        private yCenter: number,
    ) {}
    randPoint(): number[] {
        for (;;) {
            const x = (Math.random() * 2 - 1) * this.radius,
                y = (Math.random() * 2 - 1) * this.radius;
            if (x * x + y * y <= this.radius * this.radius)
                return [this.xCenter + x, this.yCenter + y];
        }
    }
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0400-0499/0478.Generate%20Random%20Point%20in%20a%20Circle/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
