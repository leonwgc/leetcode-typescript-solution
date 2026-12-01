# 2396. 严格回文的数字

脑筋急转弯 · 中等　|　[力扣原题](https://leetcode.cn/problems/strictly-palindromic-number/)　|　[返回本类目录](../README.md)

## 题目

<p>如果一个整数 <code>n</code>&nbsp;在 <code>b</code>&nbsp;进制下（<code>b</code>&nbsp;为 <code>2</code>&nbsp;到 <code>n - 2</code>&nbsp;之间的所有整数）对应的字符串&nbsp;<strong>全部</strong>&nbsp;都是 <strong>回文的</strong>&nbsp;，那么我们称这个数&nbsp;<code>n</code>&nbsp;是 <strong>严格回文</strong>&nbsp;的。</p>

<p>给你一个整数&nbsp;<code>n</code>&nbsp;，如果 <code>n</code>&nbsp;是 <strong>严格回文</strong>&nbsp;的，请返回&nbsp;<code>true</code> ，否则返回<em>&nbsp;</em><code>false</code>&nbsp;。</p>

<p>如果一个字符串从前往后读和从后往前读完全相同，那么这个字符串是 <strong>回文的</strong>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>n = 9
<b>输出：</b>false
<b>解释：</b>在 2 进制下：9 = 1001 ，是回文的。
在 3 进制下：9 = 100 ，不是回文的。
所以，9 不是严格回文数字，我们返回 false 。
注意在 4, 5, 6 和 7 进制下，n = 9 都不是回文的。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>n = 4
<b>输出：</b>false
<b>解释：</b>我们只考虑 2 进制：4 = 100 ，不是回文的。
所以我们返回 false 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>4 &lt;= n &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**脑筋急转弯**

要求 $n$ 在每一个 $2..n-2$ 进制下都是回文。 $n \ge 4$，可先看特殊进制而非真的转换所有进制。

$n=4$ 的二进制为 $100$； $n>4$ 时 $n-2$ 进制为 $12$。两者都不是回文，因此恒为假。

## 解题过程

当 $n = 4$ 时，二进制表示为 $100$，不是回文串；

当 $n \gt 4$ 时，此时 $n - 2$ 进制表示为 $12$，不是回文串。

因此，我们可以直接返回 `false`。

时间复杂度 $O(1)$，空间复杂度 $O(1)$。

## TypeScript 答案

```ts
function isStrictlyPalindromic(n: number): boolean {
    return false;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2300-2399/2396.Strictly%20Palindromic%20Number/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
