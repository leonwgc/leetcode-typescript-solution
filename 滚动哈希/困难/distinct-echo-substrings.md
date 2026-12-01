# 1316. 不同的循环子字符串

滚动哈希 · 困难　|　[力扣原题](https://leetcode.cn/problems/distinct-echo-substrings/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串&nbsp;<code>text</code> ，请你返回满足下述条件的&nbsp;<strong>不同</strong> 非空子字符串的数目：</p>

<ul>
    <li>可以写成某个字符串与其自身相连接的形式（即，可以写为 <code>a&nbsp;+ a</code>，其中 <code>a</code> 是某个字符串）。</li>
</ul>

<p>例如，<code>abcabc</code>&nbsp;就是&nbsp;<code>abc</code>&nbsp;和它自身连接形成的。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><strong>输入：</strong>text = &quot;abcabcabc&quot;
<strong>输出：</strong>3
<strong>解释：</strong>3 个子字符串分别为 &quot;abcabc&quot;，&quot;bcabca&quot; 和 &quot;cabcab&quot; 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><strong>输入：</strong>text = &quot;leetcodeleetcode&quot;
<strong>输出：</strong>2
<strong>解释：</strong>2 个子字符串为 &quot;ee&quot; 和 &quot;leetcodeleetcode&quot; 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= text.length &lt;= 2000</code></li>
    <li><code>text</code>&nbsp;只包含小写英文字母。</li>
</ul>

## 解题思路

**后缀数组与公共前缀查询**

长度为 2k 的子串是回声串，当且仅当起点 i 与 i+k 的后缀至少共享 k 个字符。同一长度的相同回声串在后缀序中连续。

## 解题过程

对每种半长，按后缀序检查回声条件。如果当前起点和上一个合格起点共享至少 2k 个字符，则属于同一个串。用相邻公共前缀的区间最小值完成常数时间比较。

## TypeScript 答案

```ts
function distinctEchoSubstrings(text: string): number {
    const { order, lcp } = lcpQuery([...text].map((c) => c.charCodeAt(0)));
    let count = 0;
    for (let k = 1; k * 2 <= text.length; k++) {
        let prev = -1;
        for (const i of order) {
            if (i + 2 * k > text.length || lcp(i, i + k) < k) continue;
            if (prev < 0 || lcp(prev, i) < 2 * k) count++;
            prev = i;
        }
    }
    return count;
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
function lcpQuery(values: number[]) {
    const { rank, height, order } = suffixIndex(values);
    const table = [height];
    for (let len = 2; len <= values.length; len *= 2) {
        const prev = table[table.length - 1],
            row: number[] = [];
        for (let i = 0; i + len <= values.length; i++)
            row.push(Math.min(prev[i], prev[i + len / 2]));
        table.push(row);
    }
    function lcp(i: number, j: number): number {
        if (i === j) return values.length - i;
        const left = Math.min(rank[i], rank[j]) + 1,
            right = Math.max(rank[i], rank[j]),
            d = Math.floor(Math.log2(right - left + 1));
        return Math.min(table[d][left], table[d][right - (1 << d) + 1]);
    }
    return { order, height, lcp };
}
```

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1300-1399/1316.Distinct%20Echo%20Substrings/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
