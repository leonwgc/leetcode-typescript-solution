# 面试题 08.05. 递归乘法

递归 · 中等　|　[力扣原题](https://leetcode.cn/problems/recursive-mulitply-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>递归乘法。 写一个递归函数，不使用 * 运算符， 实现两个正整数的相乘。可以使用加号、减号、位移，但要吝啬一些。</p>
<p> <strong>示例1:</strong></p>
<pre>
<strong> 输入</strong>：A = 1, B = 10
<strong> 输出</strong>：10
</pre>
<p> <strong>示例2:</strong></p>
<pre>
<strong> 输入</strong>：A = 3, B = 4
<strong> 输出</strong>：12
</pre>
<p> <strong>提示:</strong></p>
<ol>
<li>保证乘法范围不会溢出</li>
</ol>

## 解题思路

**递归 + 位运算**

禁止用乘法算 $A\times B$。把 $A$ 累加 $B$ 次是 $O(B)$，在乘数很大时偏慢。

$A\times B = 2A \times \lfloor B/2 \rfloor$，奇数再加一次 $A$。每次将 $B$ 折半，递归深度为 $O(\log B)$。

左移代替乘 $2$，右移代替除 $2$，并用 $B\&1$ 判断奇偶。基准 $B=1$ 直接返回 $A$。

## 解题过程

我们先判断 $B$ 是否为 $1$，如果是，那么直接返回 $A$。

否则，我们判断 $B$ 是否为奇数，如果是，那么我们可以将 $B$ 右移一位，然后递归调用函数，最后将结果左移一位，再加上 $A$。否则，我们可以将 $B$ 右移一位，然后递归调用函数，最后将结果左移一位。

时间复杂度 $O(\log n)$，空间复杂度 $O(\log n)$。其中 $n$ 是 $B$ 的大小。

## TypeScript 答案

```ts
function multiply(A: number, B: number): number {
    if (B === 1) {
        return A;
    }
    if ((B & 1) === 1) {
        return (multiply(A, B >> 1) << 1) + A;
    }
    return multiply(A, B >> 1) << 1;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/08.05.Recursive%20Mulitply/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
