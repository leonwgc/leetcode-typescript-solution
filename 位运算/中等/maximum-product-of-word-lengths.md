# 318. 最大单词长度乘积

位运算 · 中等　|　[力扣原题](https://leetcode.cn/problems/maximum-product-of-word-lengths/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串数组&nbsp;<code>words</code> ，找出并返回 <code>length(words[i]) * length(words[j])</code>&nbsp;的最大值，并且这两个单词不含有公共字母。如果不存在这样的两个单词，返回 <code>0</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例&nbsp;1：</strong></p>

<pre>
<strong>输入：</strong>words = <code>["abcw","baz","foo","bar","xtfn","abcdef"]</code>
<strong>输出：</strong><code>16
<strong>解释</strong></code><strong>：</strong><code>这两个单词为<strong> </strong>"abcw", "xtfn"</code>。</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>words = <code>["a","ab","abc","d","cd","bcd","abcd"]</code>
<strong>输出：</strong><code>4
<strong>解释</strong></code><strong>：</strong>这两个单词为 <code>"ab", "cd"</code>。</pre>

<p><strong>示例 3：</strong></p>

<pre>
<strong>输入：</strong>words = <code>["a","aa","aaa","aaaa"]</code>
<strong>输出：</strong><code>0
<strong>解释</strong></code><strong>：</strong><code>不存在这样的两个单词。</code>
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= words.length &lt;= 1000</code></li>
    <li><code>1 &lt;= words[i].length &lt;= 1000</code></li>
    <li><code>words[i]</code>&nbsp;仅包含小写字母</li>
</ul>

## 解题思路

**位运算**

两词无公共字母时长度乘积才计入。集合求交为 $O(\sigma)$，词数较多时需更快的正交判定。

把每个词压成 $26$ 位掩码，按位与为零即无公共字母。对每对 $i>j$ 检查掩码并更新最大乘积。 $n\le 1000$ 时 $O(n^2)$ 可接受。

## 解题过程

题目需要我们找到两个没有公共字母的字符串，使得它们的长度乘积最大。我们可以将每个字符串用一个二进制数 $\textit{mask}[i]$ 表示，这个二进制数的每一位表示字符串中是否含有某个字母。如果两个字符串没有公共字母，那么这两个字符串对应的二进制数的按位与的结果为 $0$，即 $\textit{mask}[i] \& \textit{mask}[j] = 0$。

我们遍历每个字符串，对于当前遍历到的字符串 $\textit{words}[i]$，我们先算出对应的二进制数 $\textit{mask}[i]$，然后再遍历 $j \in [0, i)$ 的所有字符串 $\textit{words}[j]$，检查 $\textit{mask}[i] \& \textit{mask}[j] = 0$ 是否成立，如果成立就更新答案为 $\max(\textit{ans}, |\textit{words}[i]| \times |\textit{words}[j]|)$。

遍历结束后，返回答案即可。

时间复杂度 $O(n^2 + L)$，空间复杂度 $O(n)$。其中 $n$ 是字符串数组 $\textit{words}$ 的长度，而 $L$ 是字符串数组所有字符串的长度之和。

## TypeScript 答案

```ts
function maxProduct(words: string[]): number {
    const n = words.length;
    const mask: number[] = Array(n).fill(0);
    let ans = 0;
    for (let i = 0; i < n; ++i) {
        for (const c of words[i]) {
            mask[i] |= 1 << (c.charCodeAt(0) - 'a'.charCodeAt(0));
        }
        for (let j = 0; j < i; ++j) {
            if ((mask[i] & mask[j]) === 0) {
                ans = Math.max(ans, words[i].length * words[j].length);
            }
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0300-0399/0318.Maximum%20Product%20of%20Word%20Lengths/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
