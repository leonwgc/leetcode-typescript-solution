# 1923. 最长公共子路径

哈希函数 · 困难　|　[力扣原题](https://leetcode.cn/problems/longest-common-subpath/)　|　[返回本类目录](../README.md)

## 题目

<p>一个国家由 <code>n</code> 个编号为 <code>0</code> 到 <code>n - 1</code> 的城市组成。在这个国家里，<strong>每两个</strong> 城市之间都有一条道路连接。</p>

<p>总共有 <code>m</code> 个编号为 <code>0</code> 到 <code>m - 1</code> 的朋友想在这个国家旅游。他们每一个人的路径都会包含一些城市。每条路径都由一个整数数组表示，每个整数数组表示一个朋友按顺序访问过的城市序列。同一个城市在一条路径中可能 <strong>重复</strong> 出现，但同一个城市在一条路径中不会连续出现。</p>

<p>给你一个整数 <code>n</code> 和二维数组 <code>paths</code> ，其中 <code>paths[i]</code> 是一个整数数组，表示第 <code>i</code> 个朋友走过的路径，请你返回 <strong>每一个</strong> 朋友都走过的 <strong>最长公共子路径</strong> 的长度，如果不存在公共子路径，请你返回 <code>0</code> 。</p>

<p>一个 <strong>子路径</strong> 指的是一条路径中连续的城市序列。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre>
<b>输入：</b>n = 5, paths = [[0,1,<strong>2,3</strong>,4],
                     [<strong>2,3</strong>,4],
                     [4,0,1,<strong>2,3</strong>]]
<b>输出：</b>2
<b>解释：</b>最长公共子路径为 [2,3] 。
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<b>输入：</b>n = 3, paths = [[0],[1],[2]]
<b>输出：</b>0
<b>解释：</b>三条路径没有公共子路径。
</pre>

<p><strong>示例 3：</strong></p>

<pre>
<b>输入：</b>n = 5, paths = [[<strong>0</strong>,1,2,3,4],
                     [4,3,2,1,<strong>0</strong>]]
<b>输出：</b>1
<b>解释：</b>最长公共子路径为 [0]，[1]，[2]，[3] 和 [4] 。它们长度都为 1 。</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 <= n <= 10<sup>5</sup></code></li>
    <li><code>m == paths.length</code></li>
    <li><code>2 <= m <= 10<sup>5</sup></code></li>
    <li><code>sum(paths[i].length) <= 10<sup>5</sup></code></li>
    <li><code>0 <= paths[i][j] < n</code></li>
    <li><code>paths[i]</code> 中同一个城市不会连续重复出现。</li>
</ul>

## 解题思路

**广义后缀数组与滑动窗口**

用互不相同的分隔符串联路径，任何跨两条路径相同的前缀都不会越过分隔符。覆盖全部路径的一段后缀区间，其公共前缀为相邻公共前缀的最小值。

## 解题过程

构造后缀数组后，按排名滑窗统计各路径出现次数。用单调队列维护窗口内最小公共前缀，每当覆盖所有路径就更新答案并缩短窗口。

## TypeScript 答案

```ts
function longestCommonSubpath(n: number, paths: number[][]): number {
    if (paths.length === 1) return paths[0].length;
    const values: number[] = [],
        ids: number[] = [];
    paths.forEach((p, i) => {
        for (const v of p) {
            values.push(v);
            ids.push(i);
        }
        values.push(n + i);
        ids.push(-1);
    });
    const { order, height } = suffixIndex(values),
        counts = Array<number>(paths.length).fill(0),
        deque: number[] = [];
    let head = 0,
        have = 0,
        l = 0,
        best = 0;
    for (let r = 0; r < order.length; r++) {
        const id = ids[order[r]];
        if (id >= 0 && counts[id]++ === 0) have++;
        while (deque.length > head && height[deque[deque.length - 1]] >= height[r])
            deque.pop();
        deque.push(r);
        while (have === paths.length) {
            while (head < deque.length && deque[head] <= l) head++;
            best = Math.max(best, height[deque[head]]);
            const old = ids[order[l++]];
            if (old >= 0 && --counts[old] === 0) have--;
        }
    }
    return best;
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

题面参考：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1900-1999/1923.Longest%20Common%20Subpath/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
