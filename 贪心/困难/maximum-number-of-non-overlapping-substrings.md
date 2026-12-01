# 1520. 最多的不重叠子字符串

贪心 · 困难　|　[力扣原题](https://leetcode.cn/problems/maximum-number-of-non-overlapping-substrings/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个只包含小写字母的字符串&nbsp;<code>s</code>&nbsp;，你需要找到 <code>s</code>&nbsp;中最多数目的非空子字符串，满足如下条件：</p>

<ol>
    <li>这些字符串之间互不重叠，也就是说对于任意两个子字符串&nbsp;<code>s[i..j]</code> 和&nbsp;<code>s[x..y]</code>&nbsp;，要么&nbsp;<code>j &lt; x</code>&nbsp;要么&nbsp;<code>i &gt; y</code>&nbsp;。</li>
    <li>如果一个子字符串包含字符&nbsp;<code>char</code> ，那么&nbsp;<code>s</code>&nbsp;中所有&nbsp;<code>char</code> 字符都应该在这个子字符串中。</li>
</ol>

<p>请你找到满足上述条件的最多子字符串数目。如果有多个解法有相同的子字符串数目，请返回这些子字符串总长度最小的一个解。可以证明最小总长度解是唯一的。</p>

<p>请注意，你可以以 <strong>任意</strong>&nbsp;顺序返回最优解的子字符串。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>s = "adefaddaccc"
<strong>输出：</strong>["e","f","ccc"]
<strong>解释：</strong>下面为所有满足第二个条件的子字符串：
[
&nbsp; "adefaddaccc"
&nbsp; "adefadda",
&nbsp; "ef",
&nbsp; "e",
  "f",
&nbsp; "ccc",
]
如果我们选择第一个字符串，那么我们无法再选择其他任何字符串，所以答案为 1 。如果我们选择 "adefadda" ，剩下子字符串中我们只可以选择 "ccc" ，它是唯一不重叠的子字符串，所以答案为 2 。同时我们可以发现，选择 "ef" 不是最优的，因为它可以被拆分成 2 个子字符串。所以最优解是选择 ["e","f","ccc"] ，答案为 3 。不存在别的相同数目子字符串解。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>s = "abbaccd"
<strong>输出：</strong>["d","bb","cc"]
<strong>解释：</strong>注意到解 ["d","abba","cc"] 答案也为 3 ，但它不是最优解，因为它的总长度更长。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= s.length &lt;= 10^5</code></li>
    <li><code>s</code>&nbsp;只包含小写英文字母。</li>
</ul>

## 解题思路

**贪心**

要选出尽量多段互不重叠的子串，且每段必须覆盖其中每个字符在整个字符串里的全部出现。 $n\le 10^5$，不能枚举全部子串再验证。

每个字符有确定的首次与末次出现。从某一左端出发，不断把区间扩大到内部字符的最右出现，得到一条不可再缩的合法段。所有这样的极小段构成区间图，按右端点贪心选取互不重叠者，即可同时达到数量最多且总长度最短。

## 解题过程

我们先用数组或哈希表 $\textit{first}$ 和 $\textit{last}$ 记录每个字母在 $s$ 中首次和末次出现的下标。

接下来枚举每一个出现过的字母 $c$，以 $\textit{first}[c]$ 作为候选左端点 $l$，以 $\textit{last}[c]$ 作为初始右端点 $r$。从 $l$ 向右扫描到 $r$，对扫到的每个字母 $ch$：

- 若 $\textit{first}[ch] < l$，说明该字母在 $l$ 之前还出现过，当前区间无法覆盖其全部出现，这段候选不合法，直接放弃；
- 否则将 $r$ 更新为 $\max(r, \textit{last}[ch])$，把该字母的全部出现纳入区间。

若扫描能够顺利结束，则得到一段合法子串区间 $[l, r]$。

可以证明，这些合法区间之间只可能互不相交或相互包含，不会部分重叠。因此我们将所有合法区间按右端点升序排序，再贪心选取：用变量 $\textit{end}$ 记录上一个已选区间的右端点，初始为 $-1$。从左到右遍历排序后的区间，若当前区间左端点大于 $\textit{end}$，则将其对应子串加入答案，并更新 $\textit{end}$。

按右端点排序保证了每次选择的都是结束最早的区间，从而可以选出数量最多的互不重叠子串；由于相互包含时更短的区间右端点更小，也会被优先选中，因此总长度同时最短。

时间复杂度 $O(n|\Sigma|)$，空间复杂度 $O(|\Sigma|)$。其中 $n$ 是字符串 $s$ 的长度，而 $|\Sigma|$ 是字符集的大小。本题中 $|\Sigma| = 26$。

## TypeScript 答案

```ts
function maxNumOfSubstrings(s: string): string[] {
    const n = s.length;
    const idx = (c: string) => c.charCodeAt(0) - 97;
    const first = Array(26).fill(-1);
    const last = Array(26).fill(0);
    for (let i = 0; i < n; ++i) {
        const x = idx(s[i]);
        if (first[x] === -1) {
            first[x] = i;
        }
        last[x] = i;
    }
    const segs: number[][] = [];
    for (let x = 0; x < 26; ++x) {
        if (first[x] === -1) {
            continue;
        }
        let l = first[x],
            r = last[x];
        let i = l;
        for (; i <= r; ++i) {
            const y = idx(s[i]);
            if (first[y] < l) {
                break;
            }
            r = Math.max(r, last[y]);
        }
        if (i > r) {
            segs.push([l, r]);
        }
    }
    segs.sort((a, b) => a[1] - b[1]);
    const ans: string[] = [];
    let end = -1;
    for (const [l, r] of segs) {
        if (l > end) {
            ans.push(s.slice(l, r + 1));
            end = r;
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1500-1599/1520.Maximum%20Number%20of%20Non-Overlapping%20Substrings/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
