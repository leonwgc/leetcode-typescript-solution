# 1837. K 进制表示下的各位数字总和

数学 · 简单　|　[力扣原题](https://leetcode.cn/problems/sum-of-digits-in-base-k/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数 <code>n</code>（<code>10</code> 进制）和一个基数 <code>k</code> ，请你将 <code>n</code> 从 <code>10</code> 进制表示转换为 <code>k</code> 进制表示，计算并返回转换后各位数字的 <strong>总和</strong> 。</p>

<p>转换后，各位数字应当视作是 <code>10</code> 进制数字，且它们的总和也应当按 <code>10</code> 进制表示返回。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>n = 34, k = 6
<strong>输出：</strong>9
<strong>解释：</strong>34 (10 进制) 在 6 进制下表示为 54 。5 + 4 = 9 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>n = 10, k = 10
<strong>输出：</strong>1
<strong>解释：</strong>n 本身就是 10 进制。 1 + 0 = 1 。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= n <= 100</code></li>
    <li><code>2 <= k <= 10</code></li>
</ul>

## 解题思路

**数学**

求 $n$ 在 $k$ 进制下各位数字之和。不必先转成字符串。

反复取 $n\bmod k$ 并整除 $k$，把余数累加直到 $n=0$，即按位展开。

## 解题过程

我们将 $n$ 除 $k$ 取余，直至为 $0$，余数相加即可得到结果。

时间复杂度 $O(\log_{k}n)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function sumBase(n: number, k: number): number {
    let ans = 0;
    while (n) {
        ans += n % k;
        n = Math.floor(n / k);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1800-1899/1837.Sum%20of%20Digits%20in%20Base%20K/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
