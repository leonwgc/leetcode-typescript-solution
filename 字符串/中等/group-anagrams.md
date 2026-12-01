# 49. 字母异位词分组

字符串 · 中等　|　[力扣原题](https://leetcode.cn/problems/group-anagrams/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串数组，请你将 <span data-keyword="anagram">字母异位词</span> 组合在一起。可以按任意顺序返回结果列表。</p>

<p>&nbsp;</p>

<p><strong>示例 1:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> strs = ["eat", "tea", "tan", "ate", "nat", "bat"]</p>

<p><strong>输出: </strong>[["bat"],["nat","tan"],["ate","eat","tea"]]</p>

<p><strong>解释：</strong></p>

<ul>
    <li>在 strs 中没有字符串可以通过重新排列来形成 <code>"bat"</code>。</li>
    <li>字符串 <code>"nat"</code> 和 <code>"tan"</code> 是字母异位词，因为它们可以重新排列以形成彼此。</li>
    <li>字符串 <code>"ate"</code>&nbsp;，<code>"eat"</code>&nbsp;和 <code>"tea"</code> 是字母异位词，因为它们可以重新排列以形成彼此。</li>
</ul>
</div>

<p><strong>示例 2:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> strs = [""]</p>

<p><strong>输出: </strong>[[""]]</p>
</div>

<p><strong>示例 3:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> strs = ["a"]</p>

<p><strong>输出: </strong>[["a"]]</p>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= strs.length &lt;= 10<sup>4</sup></code></li>
    <li><code>0 &lt;= strs[i].length &lt;= 100</code></li>
    <li><code>strs[i]</code>&nbsp;仅包含小写字母</li>
</ul>

## 解题思路

**哈希表**

若两两判断是否字母异位，即使对每个串先排序再比较，时间仍为 $O(n^2k \log k)$。 $n \le 10^4$、 $k \le 100$，平方比较容易超时。

一组异位词排序后得到同一个串，该串可以作为分组的键，不必再成对比较。

因此以排序后的字符串为键、原串列表为值，扫一遍放入哈希表。同一键自然聚到一起。

## 解题过程

1. 遍历字符串，对每个字符串按照**字符字典序**排序，得到一个新的字符串。
2. 以新字符串为 `key`，`[str]` 为 `value`，存入哈希表当中（`HashMap<String, List<String>>`）。
3. 后续遍历得到相同 `key` 时，将其加入到对应的 `value` 当中即可。

以 `strs = ["eat", "tea", "tan", "ate", "nat", "bat"]` 为例，遍历结束时，哈希表的状况：

| key     | value                   |
| ------- | ----------------------- |
| `"aet"` | `["eat", "tea", "ate"]` |
| `"ant"` | `["tan", "nat"] `       |
| `"abt"` | `["bat"] `              |

最后返回哈希表的 `value` 列表即可。

时间复杂度 $O(nk \log k)$。其中 $n$ 和 $k$ 分别是字符串数组的长度和字符串的最大长度。

## TypeScript 答案

```ts
function groupAnagrams(strs: string[]): string[][] {
    const d: Map<string, string[]> = new Map();
    for (const s of strs) {
        const k = s.split('').sort().join('');
        if (!d.has(k)) {
            d.set(k, []);
        }
        d.get(k)!.push(s);
    }
    return Array.from(d.values());
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/0000-0099/0049.Group%20Anagrams/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
