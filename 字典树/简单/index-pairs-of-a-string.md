# 1065. 字符串的索引对

字典树 · 简单 · 会员题　|　[力扣原题](https://leetcode.cn/problems/index-pairs-of-a-string/)　|　[返回本类目录](../README.md)

## 题目

<p>给出&nbsp;<strong>字符串 </strong><code>text</code> 和&nbsp;<strong>字符串列表</strong> <code>words</code>, 返回所有的索引对 <code>[i, j]</code> 使得子字符串 <code>text[i]...text[j]</code>（包括&nbsp;<code>i</code>&nbsp;和&nbsp;<code>j</code>）属于字符串列表 <code>words</code>。</p>

<p>按顺序返回索引对 <code>[i, j]</code>（即，按它们的第一个坐标进行排序，如果相同，则按它们的第二个坐标对它们进行排序）。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<pre>
<strong>输入: </strong>text = "thestoryofleetcodeandme", words = ["story","fleet","leetcode"]
<strong>输出: </strong>[[3,7],[9,13],[10,17]]
</pre>

<p><strong>示例 2:</strong></p>

<pre>
<strong>输入: </strong>text = "ababa", words = ["aba","ab"]
<strong>输出: </strong>[[0,1],[0,2],[2,3],[2,4]]
<strong>解释:
</strong>注意，返回的配对可以有交叉，比如，"aba" 既在 [0,2] 中也在 [2,4] 中
</pre>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= text.length &lt;= 100</code></li>
    <li><code>1 &lt;= words.length &lt;= 20</code></li>
    <li><code>1 &lt;= words[i].length &lt;= 50</code></li>
    <li><code>text</code>&nbsp;和&nbsp;<code>words[i]</code>&nbsp;都只包含小写字母。</li>
    <li>保证 <code>words</code> 中的字符串无重复。</li>
</ul>

## 解题思路

**字典树**

从文本的每个位置沿字典树向后查找，遇到一个单词结尾就得到一组下标。

## 解题过程

把单词逐字符插入树并标记终点。按递增顺序枚举起点和终点，当前边不存在即可停止，因此答案天然有序。

## TypeScript 答案

```ts
class TrieNode {
    children = new Map<string, TrieNode>();
    end = false;
}
function indexPairs(text: string, words: string[]): number[][] {
    const root = new TrieNode();
    for (const word of words) {
        let node = root;
        for (const c of word) {
            if (!node.children.has(c)) node.children.set(c, new TrieNode());
            node = node.children.get(c)!;
        }
        node.end = true;
    }
    const result: number[][] = [];
    for (let i = 0; i < text.length; i++) {
        let node = root;
        for (let j = i; j < text.length; j++) {
            const next = node.children.get(text[j]);
            if (!next) break;
            node = next;
            if (node.end) result.push([i, j]);
        }
    }
    return result;
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1065.Index%20Pairs%20of%20a%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
