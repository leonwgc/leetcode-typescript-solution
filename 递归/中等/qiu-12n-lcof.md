# LCR 189. 设计机械累加器

递归 · 中等　|　[力扣原题](https://leetcode.cn/problems/qiu-12n-lcof/)　|　[返回本类目录](../README.md)

## 题目

<p>请设计一个机械累加器，计算从 1、2... 一直累加到目标数值 <code>target</code> 的总和。注意这是一个只能进行加法操作的程序，不具备乘除、if-else、switch-case、for 循环、while 循环，及条件判断语句等高级功能。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入:</strong> target = 5
<strong>输出:&nbsp;</strong>15
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入:</strong> target = 7
<strong>输出:&nbsp;</strong>28
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= target&nbsp;&lt;= 10000</code></li>
</ul>

<p>&nbsp;</p>

## 解题思路

题目禁止乘除与循环判断，等差公式与普通循环都不能直接写。逻辑与运算具有短路性质：当 $n$ 为 $0$ 时不再递归。

## 解题过程

因此写成 $n$ 与 $n+\textit{sum}(n-1)$ 的合取，递归累加至 $0$。

## TypeScript 答案

```ts
var mechanicalAccumulator = function (n: number): number {
    return n && n + mechanicalAccumulator(n - 1);
};
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcof/%E9%9D%A2%E8%AF%95%E9%A2%9864.%20%E6%B1%821%2B2%2B%E2%80%A6%2Bn/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
