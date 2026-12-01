# 1668. 最大重复子字符串

字符串匹配 · 简单　|　[力扣原题](https://leetcode.cn/problems/maximum-repeating-substring/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串 <code>sequence</code> ，如果字符串 <code>word</code> 连续重复 <code>k</code> 次形成的字符串是 <code>sequence</code> 的一个子字符串，那么单词 <code>word</code> 的 <strong>重复值为 <code>k</code></strong><strong> </strong>。单词 <code>word</code> 的 <strong>最</strong><strong>大重复值</strong> 是单词 <code>word</code> 在 <code>sequence</code> 中最大的重复值。如果 <code>word</code> 不是 <code>sequence</code> 的子串，那么重复值 <code>k</code> 为 <code>0</code> 。</p>

<p>给你一个字符串 <code>sequence</code> 和 <code>word</code> ，请你返回 <strong>最大重复值 <code>k</code> </strong>。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<b>输入：</b>sequence = "ababc", word = "ab"
<b>输出：</b>2
<strong>解释：</strong>"abab" 是 "<strong>abab</strong>c" 的子字符串。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<b>输入：</b>sequence = "ababc", word = "ba"
<b>输出：</b>1
<strong>解释：</strong>"ba" 是 "a<strong>ba</strong>bc" 的子字符串，但 "baba" 不是 "ababc" 的子字符串。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<b>输入：</b>sequence = "ababc", word = "ac"
<b>输出：</b>0
<strong>解释：</strong>"ac" 不是 "ababc" 的子字符串。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= sequence.length <= 100</code></li>
    <li><code>1 <= word.length <= 100</code></li>
    <li><code>sequence</code> 和 <code>word</code> 都只包含小写英文字母。</li>
</ul>

## 解题思路

**直接枚举**

求 $\textit{word}$ 连续重复能作为 $\textit{sequence}$ 子串的最大次数。两串长度不超过 $100$，从 $n/\lvert \textit{word} \rvert$ 向下枚举 $k$，第一次 $\textit{word}*k$ 出现即为答案。

## 解题过程

注意到字符串长度不超过 $100$，我们直接从大到小枚举 $\textit{word}$ 的重复次数 $k$，判断 $\textit{word}$ 重复该次数后是否是 $\textit{sequence}$ 的子串，是则直接返回当前的重复次数 $k$。

时间复杂度 $O(n^2)$。其中 $n$ 为 $\textit{sequence}$ 的长度。

## TypeScript 答案

```ts
function maxRepeating(sequence: string, word: string): number {
    let n = sequence.length;
    let m = word.length;
    for (let k = Math.floor(n / m); k > 0; k--) {
        if (sequence.includes(word.repeat(k))) {
            return k;
        }
    }
    return 0;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1600-1699/1668.Maximum%20Repeating%20Substring/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
