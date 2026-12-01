# 338. 比特位计数

动态规划 · 简单　|　[力扣原题](https://leetcode.cn/problems/counting-bits/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数 <code>n</code> ，对于&nbsp;<code>0 &lt;= i &lt;= n</code> 中的每个 <code>i</code> ，计算其二进制表示中 <strong><code>1</code> 的个数</strong> ，返回一个长度为 <code>n + 1</code> 的数组 <code>ans</code> 作为答案。</p>

<p>不要使用内置函数来解决（例如，C++ 中的 <code>__builtin_popcount</code>）。</p>

<p>&nbsp;</p>

<div class="original__bRMd">
<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>n = 2
<strong>输出：</strong>[0,1,1]
<strong>解释：</strong>
0 --&gt; 0
1 --&gt; 1
2 --&gt; 10
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 5
<strong>输出：</strong>[0,1,1,2,1,2]
<strong>解释：</strong>
0 --&gt; 0
1 --&gt; 1
2 --&gt; 10
3 --&gt; 11
4 --&gt; 100
5 --&gt; 101
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= n &lt;= 10<sup>5</sup></code></li>
</ul>

<p>&nbsp;</p>

<p><strong>进阶：</strong></p>

<ul>
    <li>很容易就能实现时间复杂度为 <code>O(n log n)</code> 的解决方案，你可以在线性时间复杂度 <code>O(n)</code> 内用一趟扫描解决此问题吗？</li>
</ul>
</div>

## 解题思路

**动态规划**

方法一对每个数独立计数。 $i$ 去掉最低位 $1$ 后为 $i\&(i-1)$，其答案已知，故 $\textit{ans}[i]=\textit{ans}[i\&(i-1)]+1$。自小到大填表，总时间 $O(n)$。

## 解题过程

我们定义一个长度为 $n+1$ 的答案数组 $\textit{ans}$，初始时 $\textit{ans}[0]=0$。

对于 $1 \leq i \leq n$，我们有 $\textit{ans}[i] = \textit{ans}[i \text{ and } (i-1)] + 1$。其中 $i \text{ and } (i-1)$ 表示将 $i$ 的二进制表示中的最低位 $1$ 变成 $0$ 之后的数，显然 $i \text{ and } (i-1) < i$，且 $\textit{ans}[i \text{ and } (i-1)]$ 已经被计算出来了，我们就能以 $O(1)$ 的时间得到 $\textit{ans}[i]$。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function countBits(n: number): number[] {
    const ans: number[] = Array(n + 1).fill(0);
    for (let i = 1; i <= n; ++i) {
        ans[i] = ans[i & (i - 1)] + 1;
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0338.Counting%20Bits/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
