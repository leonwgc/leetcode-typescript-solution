# 118. 杨辉三角

数组 · 简单　|　[力扣原题](https://leetcode.cn/problems/pascals-triangle/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个非负整数&nbsp;<code>numRows</code>。</p>

<p>返回「杨辉三角」的前&nbsp;<code>numRows</code>&nbsp;行。</p>

<p>在<strong>「杨辉三角」</strong>中，每个数是它左上方和右上方的数的和。</p>

<p><img alt="" src="https://fastly.jsdelivr.net/gh/doocs/leetcode@main/solution/0100-0199/0118.Pascal%27s%20Triangle/images/1626927345-DZmfxB-PascalTriangleAnimated2.gif" /></p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<pre>
<strong>输入:</strong> numRows = 5
<strong>输出:</strong> [[1],[1,1],[1,2,1],[1,3,3,1],[1,4,6,4,1]]
</pre>

<p><strong>示例&nbsp;2:</strong></p>

<pre>
<strong>输入:</strong> numRows = 1
<strong>输出:</strong> [[1]]
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= numRows &lt;= 30</code></li>
</ul>

## 解题思路

**模拟**

第 $i$ 行由上一行相邻两项相加得到，两端为 $1$。 $\textit{numRows}\le 30$，按行模拟即可。每一行只依赖上一行，依次生成并保存。

## 解题过程

我们先创建一个答案数组 $f$，然后将 $f$ 的第一行元素设为 $[1]$。接下来，我们从第二行开始，每一行的开头和结尾元素都是 $1$，其它 $f[i][j] = f[i - 1][j - 1] + f[i - 1][j]$。

时间复杂度 $O(n^2)$，空间复杂度 $O(1)$。其中 $n$ 为给定的行数。

## TypeScript 答案

```ts
function generate(numRows: number): number[][] {
    const f: number[][] = [[1]];
    for (let i = 0; i < numRows - 1; ++i) {
        const g: number[] = [1];
        for (let j = 1; j < f[i].length; ++j) {
            g.push(f[i][j - 1] + f[i][j]);
        }
        g.push(1);
        f.push(g);
    }
    return f;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0100-0199/0118.Pascal%27s%20Triangle/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
