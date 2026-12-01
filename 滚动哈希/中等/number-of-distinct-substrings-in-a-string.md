# 1698. 字符串的不同子字符串个数

滚动哈希 · 中等 · 会员题　|　[力扣原题](https://leetcode.cn/problems/number-of-distinct-substrings-in-a-string/)　|　[返回本类目录](../README.md)

## 题目

<p>给定一个字符串 <code>s</code>，返回 <code>s</code> 的不同子字符串的个数。</p>

<p>字符串的 <strong>子字符串 </strong>是由原字符串删除开头若干个字符（可能是 0 个）并删除结尾若干个字符（可能是 0 个）形成的字符串。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>s = "aabbaba"
<strong>输出：</strong>21
<strong>解释：</strong>不同子字符串的集合是 ["a","b","aa","bb","ab","ba","aab","abb","bab","bba","aba","aabb","abba","bbab","baba","aabba","abbab","bbaba","aabbab","abbaba","aabbaba"]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>s = "abcdefg"
<strong>输出：</strong>28
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= s.length <= 500</code></li>
    <li><code>s</code> 由小写英文字母组成。</li>
</ul>

<p><b>进阶：</b>你可以以 <code>O(n)</code> 时间复杂度解决此问题吗？</p>

## 解题思路

**后缀数组计数**

每个子串都是某个后缀的前缀。处理字典序下一个后缀时，与前一后缀共享的前缀已经出现过。

## 解题过程

算出每个后缀与排名前一位的最长公共前缀，贡献为后缀长度减公共前缀长度。把所有贡献加总即为不同子串数。

## TypeScript 答案

```ts
function countDistinct(s: string): number {
    const { order, height } = suffixIndex([...s].map((c) => c.charCodeAt(0)));
    return order.reduce((sum, start, i) => sum + s.length - start - height[i], 0);
}
function suffixIndex(values: number[]) {
    const n = values.length,
        order = Array.from({ length: n }, (_, i) => i);
    let ranks = values.slice();
    for (let gap = 1; gap < n; gap *= 2) {
        order.sort(
            (a, b) => ranks[a] - ranks[b] || (ranks[a + gap] ?? -1) - (ranks[b + gap] ?? -1),
        );
        const next = Array<number>(n).fill(0);
        for (let i = 1; i < n; i++) {
            const a = order[i - 1],
                b = order[i];
            next[b] =
                next[a] +
                Number(
                    ranks[a] !== ranks[b] || (ranks[a + gap] ?? -1) !== (ranks[b + gap] ?? -1),
                );
        }
        ranks = next;
        if (ranks[order[n - 1]] === n - 1) break;
    }
    const rank = Array<number>(n);
    order.forEach((v, i) => (rank[v] = i));
    const height = Array<number>(n).fill(0);
    for (let i = 0, k = 0; i < n; i++) {
        const r = rank[i];
        if (!r) {
            k = 0;
            continue;
        }
        const j = order[r - 1];
        while (i + k < n && j + k < n && values[i + k] === values[j + k]) k++;
        height[r] = k;
        if (k) k--;
    }
    return { order, rank, height };
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1600-1699/1698.Number%20of%20Distinct%20Substrings%20in%20a%20String/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
