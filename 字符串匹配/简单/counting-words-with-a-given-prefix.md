# 2185. 统计包含给定前缀的字符串

字符串匹配 · 简单　|　[力扣原题](https://leetcode.cn/problems/counting-words-with-a-given-prefix/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串数组 <code>words</code> 和一个字符串 <code>pref</code> 。</p>

<p>返回 <code>words</code><em> </em>中以 <code>pref</code> 作为 <strong>前缀</strong> 的字符串的数目。</p>

<p>字符串 <code>s</code> 的 <strong>前缀</strong> 就是&nbsp; <code>s</code> 的任一前导连续字符串。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>words = ["pay","<em><strong>at</strong></em>tention","practice","<em><strong>at</strong></em>tend"], <code>pref </code>= "at"
<strong>输出：</strong>2
<strong>解释：</strong>以 "at" 作为前缀的字符串有两个，分别是："<em><strong>at</strong></em>tention" 和 "<em><strong>at</strong></em>tend" 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>words = ["leetcode","win","loops","success"], <code>pref </code>= "code"
<strong>输出：</strong>0
<strong>解释：</strong>不存在以 "code" 作为前缀的字符串。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= words.length &lt;= 100</code></li>
    <li><code>1 &lt;= words[i].length, pref.length &lt;= 100</code></li>
    <li><code>words[i]</code> 和 <code>pref</code> 由小写英文字母组成</li>
</ul>

## 解题思路

**一次遍历**

统计以 $\textit{pref}$ 开头的单词个数。单词数量与长度都不大，对每个词做前缀判断即可。

$\texttt{startswith}$ 比较至多 $|\textit{pref}|$ 个字符。

答案为真值之和。

## 解题过程

根据题目描述，我们遍历字符串数组 `words` 中的每个字符串 $w$，判断其是否以 $\textit{pref}$ 作为前缀，如果是，则答案加一。

时间复杂度 $O(nm)$，空间复杂度 $O(1)$。其中 $n$ 和 $m$ 分别是字符串数组 $\textit{words}$ 和字符串 $\textit{pref}$ 的长度。

## TypeScript 答案

```ts
function prefixCount(words: string[], pref: string): number {
    return words.reduce((r, s) => (r += s.startsWith(pref) ? 1 : 0), 0);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2100-2199/2185.Counting%20Words%20With%20a%20Given%20Prefix/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
