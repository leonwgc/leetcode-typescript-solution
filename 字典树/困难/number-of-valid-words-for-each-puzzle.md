# 1178. 猜字谜

字典树 · 困难　|　[力扣原题](https://leetcode.cn/problems/number-of-valid-words-for-each-puzzle/)　|　[返回本类目录](../README.md)

## 题目

<p>外国友人仿照中国字谜设计了一个英文版猜字谜小游戏，请你来猜猜看吧。</p>

<p>字谜的迷面 <code>puzzle</code> 按字符串形式给出，如果一个单词 <code>word</code> 符合下面两个条件，那么它就可以算作谜底：</p>

<ul>
    <li>单词 <code>word</code> 中包含谜面 <code>puzzle</code> 的第一个字母。</li>
    <li>单词 <code>word</code> 中的每一个字母都可以在谜面 <code>puzzle</code> 中找到。<br />
    例如，如果字谜的谜面是 "abcdefg"，那么可以作为谜底的单词有 "faced", "cabbage", 和 "baggage"；而 "beefed"（不含字母 "a"）以及 "based"（其中的 "s" 没有出现在谜面中）都不能作为谜底。</li>
</ul>

<p>返回一个答案数组 <code>answer</code>，数组中的每个元素 <code>answer[i]</code> 是在给出的单词列表 <code>words</code> 中可以作为字谜迷面 <code>puzzles[i]</code> 所对应的谜底的单词数目。</p>

<p> </p>

<p><strong>示例：</strong></p>

<pre>
<strong>输入：</strong>
words = ["aaaa","asas","able","ability","actt","actor","access"],
puzzles = ["aboveyz","abrodyz","abslute","absoryz","actresz","gaswxyz"]
<strong>输出：</strong>[1,1,3,2,4,0]
<strong>解释：</strong>
1 个单词可以作为 "aboveyz" 的谜底 : "aaaa"
1 个单词可以作为 "abrodyz" 的谜底 : "aaaa"
3 个单词可以作为 "abslute" 的谜底 : "aaaa", "asas", "able"
2 个单词可以作为 "absoryz" 的谜底 : "aaaa", "asas"
4 个单词可以作为 "actresz" 的谜底 : "aaaa", "asas", "actt", "access"
没有单词可以作为 "gaswxyz" 的谜底，因为列表中的单词都不含字母 'g'。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= words.length <= 10^5</code></li>
    <li><code>4 <= words[i].length <= 50</code></li>
    <li><code>1 <= puzzles.length <= 10^4</code></li>
    <li><code>puzzles[i].length == 7</code></li>
    <li><code>words[i][j]</code>, <code>puzzles[i][j]</code> 都是小写英文字母。</li>
    <li>每个 <code>puzzles[i]</code> 所包含的字符都不重复。</li>
</ul>

## 解题思路

**状态压缩 + 哈希表 + 子集枚举**

合法单词的字母集合是谜面集合的子集，且必须含谜面首字母。单词与谜面均短、字母种类少，可压成位掩码。先统计每个单词掩码的出现次数；谜面长度固定为 $7$，枚举其子集并累加含首字母的那些掩码计数。对单词枚举全部谜面则过大。

## 解题过程

根据题目描述，对于字谜数组 $\textit{puzzles}$ 中的每一个字谜 $p$，我们需要统计有多少个单词 $w$ 包含了字谜 $p$ 的第一个字母，且 $w$ 的每一个字母都可以在 $p$ 中找到。

由于每个单词重复的字母只需要统计一次，因此，我们可以使用二进制状态压缩的方法，将每个单词 $w$ 转换成一个二进制数 $\textit{mask}$，其中 $\textit{mask}$ 的第 $i$ 位为 $1$，当且仅当字母 $i$ 在单词 $w$ 中出现过。我们用哈希表 $\textit{cnt}$ 统计所有单词的状态压缩后的值出现的次数。

接下来，遍历字谜数组 $\textit{puzzles}$，对于每一个字谜 $p$，我们注意到其长度固定为 $7$，因此我们只需要枚举 $p$ 的子集，如果该子集包含 $p$ 的第一个字母，那么我们查找其在哈希表中对应的值并累加到当前字谜的答案中。

遍历结束后，我们就可以得到字谜数组 $\textit{puzzles}$ 中每个字谜对应的谜底数量，将其返回即可。

时间复杂度 $O(m|w| + n 2^{|p|})$，空间复杂度 $O(m)$。其中 $m$ 和 $n$ 分别为数组 $\textit{words}$ 和 $\textit{puzzles}$ 的长度，而 $|w|$ 和 $|p|$ 分别为数组 $\textit{words}$ 中单词的最大长度和数组 $\textit{puzzles}$ 中字谜的长度。

## TypeScript 答案

```ts
function findNumOfValidWords(words: string[], puzzles: string[]): number[] {
    const cnt: Map<number, number> = new Map();
    for (const w of words) {
        let mask = 0;
        for (const c of w) {
            mask |= 1 << (c.charCodeAt(0) - 97);
        }
        cnt.set(mask, (cnt.get(mask) || 0) + 1);
    }
    const ans: number[] = [];
    for (const p of puzzles) {
        let mask = 0;
        for (const c of p) {
            mask |= 1 << (c.charCodeAt(0) - 97);
        }
        let x = 0;
        const i = p.charCodeAt(0) - 97;
        for (let j = mask; j; j = (j - 1) & mask) {
            if ((j >> i) & 1) {
                x += cnt.get(j) || 0;
            }
        }
        ans.push(x);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1100-1199/1178.Number%20of%20Valid%20Words%20for%20Each%20Puzzle/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
