# 1160. 拼写单词

计数 · 简单　|　[力扣原题](https://leetcode.cn/problems/find-words-that-can-be-formed-by-characters/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个字符串数组&nbsp;<code>words</code>&nbsp;和一个字符串 <code>chars</code>。</p>

<p>如果字符串可以由 <code>chars</code> 中的字符组成（每个字符在 <strong>每个</strong>&nbsp;<code>words</code> 中只能使用一次），则认为它是好的。</p>

<p>返回&nbsp;<code>words</code>&nbsp;中所有好的字符串的长度之和。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>words = ["cat","bt","hat","tree"], chars = "atach"
<strong>输出：</strong>6
<strong>解释： </strong>
可以形成字符串 "cat" 和 "hat"，所以答案是 3 + 3 = 6。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>words = ["hello","world","leetcode"], chars = "welldonehoneyr"
<strong>输出：</strong>10
<strong>解释：</strong>
可以形成字符串 "hello" 和 "world"，所以答案是 5 + 5 = 10。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= words.length &lt;= 1000</code></li>
    <li><code>1 &lt;= words[i].length, chars.length&nbsp;&lt;= 100</code></li>
    <li><code>words[i]</code>&nbsp;和&nbsp;<code>chars</code> 中都仅包含小写英文字母</li>
</ul>

## 解题思路

**计数**

单词能否由 $\textit{chars}$ 拼出，取决于每种字母的用量不超过库存。对每个单词再扫描 $\textit{chars}$ 会重复计数。先统计 $\textit{chars}$ 的频次，再对每个词做频次比较：任一字母超出则不可用，否则把词长累加。字母表大小为常数，比较为线性。

## 解题过程

我们可以用一个长度为 $26$ 的数组 $\textit{cnt}$ 统计字符串 $\textit{chars}$ 中每个字母出现的次数。

然后遍历字符串数组 $\textit{words}$，对于每个字符串 $w$，我们用一个长度为 $26$ 的数组 $wc$ 统计字符串 $w$ 中每个字母出现的次数，如果对于每个字母 $c$， $wc[c] \leq \textit{cnt}[c]$，那么我们就可以用 $\textit{chars}$ 中的字母拼写出字符串 $w$，否则我们无法拼写出字符串 $w$。如果可以拼写出字符串 $w$，那么我们就将字符串 $w$ 的长度加到答案中。

遍历结束后，即可得到答案。

时间复杂度 $O(L)$，空间复杂度 $O(C)$。其中 $L$ 为题目中所有字符串的长度之和；而 $C$ 为字符集的大小，本题中 $C = 26$。

## TypeScript 答案

```ts
function countCharacters(words: string[], chars: string): number {
    const idx = (c: string) => c.charCodeAt(0) - 'a'.charCodeAt(0);
    const cnt = new Array(26).fill(0);
    for (const c of chars) {
        cnt[idx(c)]++;
    }
    let ans = 0;
    for (const w of words) {
        const wc = new Array(26).fill(0);
        let ok = true;
        for (const c of w) {
            if (++wc[idx(c)] > cnt[idx(c)]) {
                ok = false;
                break;
            }
        }
        if (ok) {
            ans += w.length;
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1100-1199/1160.Find%20Words%20That%20Can%20Be%20Formed%20by%20Characters/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
