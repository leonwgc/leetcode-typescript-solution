# 10. 正则表达式匹配

递归 · 困难　|　[力扣原题](https://leetcode.cn/problems/regular-expression-matching/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串&nbsp;<code>s</code>&nbsp;和一个字符规律&nbsp;<code>p</code>，请你来实现一个支持 <code>'.'</code>&nbsp;和&nbsp;<code>'*'</code>&nbsp;的正则表达式匹配。</p>

<ul>
    <li><code>'.'</code> 匹配任意单个字符</li>
    <li><code>'*'</code> 匹配零个或多个前面的那一个元素</li>
</ul>

<p>返回一个布尔值，表示匹配是否覆盖整个输入字符串（而非部分）。</p>
&nbsp;

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>s = "aa", p = "a"
<strong>输出：</strong>false
<strong>解释：</strong>"a" 无法匹配 "aa" 整个字符串。
</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入：</strong>s = "aa", p = "a*"
<strong>输出：</strong>true
<strong>解释：</strong>因为 '*' 代表可以匹配零个或多个前面的那一个元素, 在这里前面的元素就是 'a'。因此，字符串 "aa" 可被视为 'a' 重复了一次。
</pre>

<p><strong>示例&nbsp;3：</strong></p>

<pre>
<strong>输入：</strong>s = "ab", p = ".*"
<strong>输出：</strong>true
<strong>解释：</strong>".*" 表示可匹配零个或多个（'*'）任意字符（'.'）。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= s.length&nbsp;&lt;= 20</code></li>
    <li><code>1 &lt;= p.length&nbsp;&lt;= 20</code></li>
    <li><code>s</code>&nbsp;只包含从&nbsp;<code>a-z</code>&nbsp;的小写字母。</li>
    <li><code>p</code>&nbsp;只包含从&nbsp;<code>a-z</code>&nbsp;的小写字母，以及字符&nbsp;<code>.</code>&nbsp;和&nbsp;<code>*</code>。</li>
    <li>保证每次出现字符&nbsp;<code>*</code> 时，前面都匹配到有效的字符</li>
</ul>

## 解题思路

**递归与记忆化**

保存文本下标和模式下标。星号可以忽略整组，也可以在当前字符匹配时多消费一个字符。

## 解题过程

先处理模式耗尽的情况。遇到星号分别尝试跳过和消费，否则两边同时前进。每个下标对只计算一次。

## TypeScript 答案

```ts
function isMatch(s: string, p: string): boolean {
    const memo = new Map<string, boolean>();
    function visit(i: number, j: number): boolean {
        if (j === p.length) return i === s.length;
        const key = i + ',' + j;
        if (memo.has(key)) return memo.get(key)!;
        const same = i < s.length && (s[i] === p[j] || p[j] === '.');
        const answer =
            p[j + 1] === '*'
                ? visit(i, j + 2) || (same && visit(i + 1, j))
                : same && visit(i + 1, j + 1);
        memo.set(key, answer);
        return answer;
    }
    return visit(0, 0);
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0010.Regular%20Expression%20Matching/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
