# 面试题 16.07. 最大数值

脑筋急转弯 · 简单　|　[力扣原题](https://leetcode.cn/problems/maximum-lcci/)　|　[返回本类目录](../README.md)

## 题目

<p>编写一个方法，找出两个数字<code>a</code>和<code>b</code>中最大的那一个。不得使用if-else或其他比较运算符。</p>
<p><strong>示例：</strong></p>
<pre><strong>输入：</strong> a = 1, b = 2
<strong>输出：</strong> 2
</pre>

## 解题思路

**位运算**

不用比较运算求 $\max(a,b)$。条件分支或 `if` 通常会编译成比较。

$a-b$ 的符号位标明谁更大：符号为 $1$ 则 $a<b$。

取出 $64$ 位视图下的符号位 $k$，返回 $a(k\oplus 1)+b k$。用位运算与乘法选择，而不写关系运算符。

## 解题过程

我们可以提取 $a-b$ 的符号位 $k$，如果符号位为 $1$，说明 $a \lt b$；如果符号位为 $0$，说明 $a \ge b$。

那么最后的结果就是 $a \times (k \oplus 1) + b \times k$。

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function maximum(a: number, b: number): number {
    const k: number = Number(((BigInt(a) - BigInt(b)) >> BigInt(63)) & BigInt(1));
    return a * (k ^ 1) + b * k;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/lcci/16.07.Maximum/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
