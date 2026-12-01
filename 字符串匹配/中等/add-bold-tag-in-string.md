# 616. 给字符串添加加粗标签

字符串匹配 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/add-bold-tag-in-string/)　|　[返回本类目录](../README.md)

## 题目

<p>给定字符串 <code>s</code> 和字符串数组 <code>words</code>。</p>

<p>对于 <code>s</code> 内部的子字符串，若其存在于 <code>words</code> 数组中， 则通过添加闭合的粗体标签<meta charset="UTF-8" />&nbsp;<code>&lt;b&gt;</code>&nbsp;和&nbsp;<code>&lt;/b&gt;</code>&nbsp;进行加粗标记。</p>

<ul>
    <li>如果两个这样的子字符串重叠，你应该仅使用一对闭合的粗体标签将它们包围起来。</li>
    <li>如果被粗体标签包围的两个子字符串是连续的，你应该将它们合并。</li>
</ul>

<p>返回添加加粗标签后的字符串 <code>s</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong> s = "abcxyz123", words = ["abc","123"]
<strong>输出：</strong>"&lt;b&gt;abc&lt;/b&gt;xyz&lt;b&gt;123&lt;/b&gt;"
<strong>解释：</strong>两个单词字符串是 s 的子字符串，如下所示: "abcxyz123"。
我们在每个子字符串之前添加&lt;b&gt;，在每个子字符串之后添加&lt;/b&gt;。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>s = "aaabbb", words = ["aa","b"]
<strong>输出：</strong>"&lt;b&gt;aaabbb&lt;/b&gt;"
<strong>解释：</strong>
"aa"作为子字符串出现了两次: "<u>aa</u>abbb" 和 "a<u>aa</u>bbb"。
"b"作为子字符串出现了三次: "aaa<u>b</u>bb"、"aaab<u>b</u>b" 和 "aaabb<u>b</u>"。
我们在每个子字符串之前添加&lt;b&gt;，在每个子字符串之后添加&lt;/b&gt;: "&lt;b&gt;a&lt;b&gt;a&lt;/b&gt;a&lt;/b&gt;&lt;b&gt;b&lt;/b&gt;&lt;b&gt;b&lt;/b&gt;&lt;b&gt;b&lt;/b&gt;"。
由于前两个&lt;b&gt;重叠，把它们合并得到: "&lt;b&gt;aaa&lt;/b&gt;&lt;b&gt;b&lt;/b&gt;&lt;b&gt;b&lt;/b&gt;&lt;b&gt;b&lt;/b&gt;"。
由于现在这四个&lt;b&gt;是连续的，把它们合并得到: "&lt;b&gt;aaabbb&lt;/b&gt;"。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 1000</code></li>
    <li><code>0 &lt;= words.length &lt;= 100</code></li>
    <li><code>1 &lt;= words[i].length &lt;= 1000</code></li>
    <li><code>s</code> 和 <code>words[i]</code> 由英文字母和数字组成</li>
    <li><code>words</code> 中的所有值 <strong>互不相同</strong></li>
</ul>

<p>&nbsp;</p>

<p><strong>注：</strong>此题与「758 - 字符串中的加粗单词」相同 - <a href="https://leetcode.cn/problems/bold-words-in-string">https://leetcode.cn/problems/bold-words-in-string</a></p>

<p>&nbsp;</p>

## 解题思路

**区间合并与标记**

一个下标只要被任一单词覆盖就需要加粗。先标记覆盖位置，再把连续标记合并成同一对标签。

## 解题过程

从每个匹配起点到词尾标记为真，允许重叠出现。扫描文本，仅在覆盖状态变化的边界输出开始或结束标签。

## TypeScript 答案

```ts
function addBoldTag(s: string, words: string[]): string {
    const diff = Array<number>(s.length + 1).fill(0);
    for (const w of words)
        for (let i = s.indexOf(w); i >= 0; i = s.indexOf(w, i + 1)) {
            diff[i]++;
            diff[i + w.length]--;
        }
    let depth = 0,
        result = '';
    for (let i = 0; i < s.length; i++) {
        const old = depth;
        depth += diff[i];
        if (!old && depth) result += '<b>';
        if (old && !depth) result += '</b>';
        result += s[i];
    }
    return result + (depth ? '</b>' : '');
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0600-0699/0616.Add%20Bold%20Tag%20in%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
