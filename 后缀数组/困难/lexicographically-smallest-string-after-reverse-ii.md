# 3735. 反转后字典序最小的字符串 II

后缀数组 · 困难 · 会员题　|　[力扣原题](https://leetcode.cn/problems/lexicographically-smallest-string-after-reverse-ii/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个由小写英文字母组成的、长度为 <code>n</code> 的字符串 <code>s</code>。</p>

<p>你 必须执行 <strong>恰好&nbsp;</strong>一次操作：选择一个整数 <code>k</code>，满足 <code>1 &lt;= k &lt;= n</code>，然后执行以下两个选项之一：</p>

<ul>
    <li>反转 <code>s</code> 的 <strong>前</strong>&nbsp;<code>k</code> 个字符，或</li>
    <li>反转 <code>s</code> 的&nbsp;<strong>后</strong>&nbsp;<code>k</code> 个字符。</li>
</ul>

<p>返回在 <strong>恰好</strong>&nbsp;执行一次此类操作后可以获得的 <strong>字典序最小&nbsp;</strong>的字符串。</p>

<p>如果字符串 <code>a</code> 和字符串 <code>b</code> 在第一个不同的位置上，<code>a</code> 中的字母在字母表中比 <code>b</code> 中对应的字母出现得更早，则称字符串 <code>a</code>&nbsp;<strong>字典序小于&nbsp;</strong>字符串 <code>b</code>。如果前 <code>min(a.length, b.length)</code> 个字符都相同，则较短的字符串字典序较小。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">s = "dcab"</span></p>

<p><strong>输出:</strong> <span class="example-io">"acdb"</span></p>

<p><strong>解释:</strong></p>

<ul>
    <li>选择 <code>k = 3</code>，反转前 3 个字符。</li>
    <li>将 <code>"dca"</code> 反转为 <code>"acd"</code>，得到的字符串 <code>s = "acdb"</code>，这是可获得的字典序最小的字符串。</li>
</ul>
</div>

<p><strong class="example">示例 2:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">s = "abba"</span></p>

<p><strong>输出:</strong> <span class="example-io">"aabb"</span></p>

<p><strong>解释:</strong></p>

<ul>
    <li>选择 <code>k = 3</code>，反转后 3 个字符。</li>
    <li>将 <code>"bba"</code> 反转为 <code>"abb"</code>，得到的字符串是 <code>"aabb"</code>，这是可获得的字典序最小的字符串。</li>
</ul>
</div>

<p><strong class="example">示例 3:</strong></p>

<div class="example-block">
<p><strong>输入:</strong> <span class="example-io">s = "zxy"</span></p>

<p><strong>输出:</strong> <span class="example-io">"xzy"</span></p>

<p><strong>解释:</strong></p>

<ul>
    <li>选择 <code>k = 2</code>，反转前 2 个字符。</li>
    <li>将 <code>"zx"</code> 反转为 <code>"xz"</code>，得到的字符串是 <code>"xzy"</code>，这是可获得的字典序最小的字符串。</li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示:</strong></p>

<ul>
    <li><code>1 &lt;= n == s.length &lt;= 10<sup>5</sup></code></li>
    <li><code>s</code> 由小写英文字母组成。</li>
</ul>

## 解题思路

**后缀数组比较分段字符串**

反转前缀或后缀后的结果，都能表示成原串与逆串的至多两段。比较两个候选时，用后缀公共前缀一次跳过相同部分，避免构造全部候选。

## 解题过程

拼接原串、分隔符和逆串，预处理后缀排名及公共前缀查询。枚举切点，用分段游标比较候选与当前最优，只在最后一次性还原最优字符串。

## TypeScript 答案

```ts
function lexSmallest(s: string): string {
    const n = s.length,
        rev = [...s].reverse().join(''),
        text = s + '#' + rev,
        start = n + 1,
        { lcp } = lcpQuery([...text].map((c) => c.charCodeAt(0)));
    type Segment = [number, number];
    let best: Segment[] = [[0, n]];
    function smaller(a: Segment[], b: Segment[]): boolean {
        let i = 0,
            j = 0,
            x = 0,
            y = 0;
        while (i < a.length && j < b.length) {
            const [p, m] = a[i],
                [q, k] = b[j];
            const len = Math.min(m - x, k - y),
                same = Math.min(len, lcp(p + x, q + y));
            if (same < len) return text[p + x + same] < text[q + y + same];
            x += len;
            y += len;
            if (x === m) {
                i++;
                x = 0;
            }
            if (y === k) {
                j++;
                y = 0;
            }
        }
        return false;
    }
    for (let k = 1; k <= n; k++) {
        const prefix: Segment[] = [[start + n - k, k]],
            suffix: Segment[] = [];
        if (k < n) {
            prefix.push([k, n - k]);
            suffix.push([0, n - k]);
        }
        suffix.push([start, k]);
        if (smaller(prefix, best)) best = prefix;
        if (smaller(suffix, best)) best = suffix;
    }
    return best.map(([i, len]) => text.slice(i, i + len)).join('');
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

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3700-3799/3735.Lexicographically%20Smallest%20String%20After%20Reverse%20II/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
