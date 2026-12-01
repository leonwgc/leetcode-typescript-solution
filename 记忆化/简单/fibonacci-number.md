# 509. 斐波那契数

记忆化 · 简单　|　[力扣原题](https://leetcode.cn/problems/fibonacci-number/)　|　[返回本类目录](../README.md)

## 题目

<p><strong>斐波那契数</strong>&nbsp;（通常用&nbsp;<code>F(n)</code> 表示）形成的序列称为 <strong>斐波那契数列</strong> 。该数列由&nbsp;<code>0</code> 和 <code>1</code> 开始，后面的每一项数字都是前面两项数字的和。也就是：</p>

<pre>
F(0) = 0，F(1)&nbsp;= 1
F(n) = F(n - 1) + F(n - 2)，其中 n &gt; 1
</pre>

<p>给定&nbsp;<code>n</code> ，请计算 <code>F(n)</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>n = 2
<strong>输出：</strong>1
<strong>解释：</strong>F(2) = F(1) + F(0) = 1 + 0 = 1
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 3
<strong>输出：</strong>2
<strong>解释：</strong>F(3) = F(2) + F(1) = 1 + 1 = 2
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>n = 4
<strong>输出：</strong>3
<strong>解释：</strong>F(4) = F(3) + F(2) = 2 + 1 = 3
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>0 &lt;= n &lt;= 30</code></li>
</ul>

## 解题思路

**递推**

斐波那契满足 $F_n = F_{n-1} + F_{n-2}$。直接递归会重复计算同一子问题； $n \le 30$ 虽小，仍宜改成递推。

用两个变量滚动保存相邻两项，迭代 $n$ 次即可得到 $F_n$，时间和空间均为线性与常数。

## 解题过程

我们定义两个变量 $a$ 和 $b$，初始时 $a = 0$, $b = 1$。

接下来，我们进行 $n$ 次循环，每次循环中，我们将 $a$ 和 $b$ 的值分别更新为 $b$ 和 $a + b$。

最后，返回 $a$ 即可。

时间复杂度 $O(n)$，空间复杂度 $O(1)$。其中 $n$ 为题目给定的整数 $n$。

## TypeScript 答案

```ts
function fib(n: number): number {
    let [a, b] = [0, 1];
    while (n--) {
        [a, b] = [b, a + b];
    }
    return a;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0500-0599/0509.Fibonacci%20Number/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
