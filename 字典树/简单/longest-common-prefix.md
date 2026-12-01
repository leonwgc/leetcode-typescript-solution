# 14. 最长公共前缀

字典树 · 简单　|　[力扣原题](https://leetcode.cn/problems/longest-common-prefix/)　|　[返回本类目录](../README.md)

## 题目

<p>编写一个函数来查找字符串数组中的最长公共前缀。</p>

<p>如果不存在公共前缀，返回空字符串&nbsp;<code>""</code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<pre>
<strong>输入：</strong>strs = ["flower","flow","flight"]
<strong>输出：</strong>"fl"
</pre>

<p><strong class="example">示例 2：</strong></p>

<pre>
<strong>输入：</strong>strs = ["dog","racecar","car"]
<strong>输出：</strong>""
<strong>解释：</strong>输入不存在公共前缀。</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= strs.length &lt;= 200</code></li>
    <li><code>0 &lt;= strs[i].length &lt;= 200</code></li>
    <li><code>strs[i]</code>&nbsp;如果非空，则仅由小写英文字母组成</li>
</ul>

## 解题思路

**字符比较**

拿第一个字符串作为候选前缀，再依次用其余字符串去截短它，时间复杂度为 $O(nm)$。 $n, m \le 200$，可以接受。字典树也能维护公共前缀，但对这道题而言结构过重。

公共前缀只会变短：某一列一旦对不上，更长的前缀不可能存在。把各串按列对齐，第 $i$ 列全部相同，才可能把前缀延长到位置 $i$。因此以 $\textit{strs}[0]$ 为基准按列比较，遇到长度不够或字符不同就立即返回，不必先建树。

## 解题过程

我们以第一个字符串 $\textit{strs}[0]$ 为基准，依次比较后面的字符串的第 $i$ 个字符是否与 $\textit{strs}[0]$ 的第 $i$ 个字符相同，如果相同则继续比较下一个字符，否则返回 $\textit{strs}[0]$ 的前 $i$ 个字符。

遍历结束，说明所有字符串的前 $i$ 个字符都相同，返回 $\textit{strs}[0]$ 即可。

时间复杂度 $O(nm)$，空间复杂度 $O(1)$。其中 $n$ 和 $m$ 分别为字符串数组的长度以及字符串的最小长度。

## TypeScript 答案

```ts
function longestCommonPrefix(strs: string[]): string {
    const len = strs.reduce((r, s) => Math.min(r, s.length), Infinity);
    for (let i = len; i > 0; i--) {
        const target = strs[0].slice(0, i);
        if (strs.every(s => s.slice(0, i) === target)) {
            return target;
        }
    }
    return '';
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0014.Longest%20Common%20Prefix/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
