# 1044. 最长重复子串

哈希函数 · 困难　|　[力扣原题](https://leetcode.cn/problems/longest-duplicate-substring/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个字符串 <code>s</code> ，考虑其所有 <em>重复子串</em> ：即&nbsp;<code>s</code> 的（连续）子串，在 <code>s</code> 中出现 2 次或更多次。这些出现之间可能存在重叠。</p>

<p>返回 <strong>任意一个</strong> 可能具有最长长度的重复子串。如果 <code>s</code> 不含重复子串，那么答案为 <code>""</code> 。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>s = "banana"
<strong>输出：</strong>"ana"
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>s = "abcd"
<strong>输出：</strong>""
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>2 &lt;= s.length &lt;= 3 * 10<sup>4</sup></code></li>
    <li><code>s</code> 由小写英文字母组成</li>
</ul>

## 解题思路

**后缀数组与最长公共前缀**

重复子串一定是至少两个后缀的公共前缀。按字典序排序后，同一前缀的后缀连续，取相邻后缀的最大公共前缀即可。

## 解题过程

用倍增排名构造后缀数组，再用 Kasai 算法计算相邻后缀的公共前缀长度。找到最大长度对应的起点并截取子串，无重复时返回空串。

## TypeScript 答案

```ts
function longestDupSubstring(s: string): string {
    const { order, height } = suffixIndex([...s].map((c) => c.charCodeAt(0)));
    let best = 0,
        pos = 0;
    for (let i = 1; i < height.length; i++)
        if (height[i] > best) {
            best = height[i];
            pos = order[i];
        }
    return s.slice(pos, pos + best);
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

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1044.Longest%20Duplicate%20Substring/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
