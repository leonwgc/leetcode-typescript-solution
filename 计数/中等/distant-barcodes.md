# 1054. 距离相等的条形码

计数 · 中等　|　[力扣原题](https://leetcode.cn/problems/distant-barcodes/)　|　[返回本类目录](../README.md)

## 题目

<p>在一个仓库里，有一排条形码，其中第 <code>i</code> 个条形码为&nbsp;<code>barcodes[i]</code>。</p>

<p>请你重新排列这些条形码，使其中任意两个相邻的条形码不能相等。 你可以返回任何满足该要求的答案，此题保证存在答案。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre>
<strong>输入：</strong>barcodes = [1,1,1,2,2,2]
<strong>输出：</strong>[2,1,2,1,2,1]
</pre>

<p><strong>示例 2：</strong></p>

<pre>
<strong>输入：</strong>barcodes = [1,1,1,1,2,2,3,3]
<strong>输出：</strong>[1,3,1,3,2,1,2,1]</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= barcodes.length &lt;= 10000</code></li>
    <li><code>1 &lt;= barcodes[i] &lt;= 10000</code></li>
</ul>

## 解题思路

**计数 + 排序**

相邻不能相同，出现次数最多的值不超过 $\lceil n/2\rceil$ 时一定有解。把高频值尽量隔开放，先铺偶数下标再铺奇数下标即可错开。

按频次降序、值升序排列，使相同数相邻且高频在前，再把前一半写入偶数位、后一半写入奇数位。

这样最频繁的值优先占据相隔的偶数槽，不会与自己相邻。

## 解题过程

我们先用哈希表或数组 $\textit{cnt}$ 统计数组 $\textit{barcodes}$ 中各个数出现的次数，然后将 $\textit{barcodes}$ 中的数按照它们在 $\textit{cnt}$ 中出现的次数从大到小排序，如果出现次数相同，那么就按照数的大小从小到大排序（确保相同的数相邻）。

接下来，我们创建一个长度为 $n$ 的答案数组 $\textit{ans}$，然后遍历排好序的 $\textit{barcodes}$，将元素依次填入答案数组的 $0, 2, 4, \cdots$ 等偶数下标位置，然后将剩余元素依次填入答案数组的 $1, 3, 5, \cdots$ 等奇数下标位置即可。

时间复杂度 $O(n \log n)$，空间复杂度 $O(M)$。其中 $n$ 和 $M$ 分别是数组 $\textit{barcodes}$ 的长度以及数组 $\textit{barcodes}$ 中的最大值。

## TypeScript 答案

```ts
function rearrangeBarcodes(barcodes: number[]): number[] {
    const mx = Math.max(...barcodes);
    const cnt = Array(mx + 1).fill(0);
    for (const x of barcodes) {
        ++cnt[x];
    }
    barcodes.sort((a, b) => (cnt[a] === cnt[b] ? a - b : cnt[b] - cnt[a]));
    const n = barcodes.length;
    const ans = Array(n);
    for (let k = 0, j = 0; k < 2; ++k) {
        for (let i = k; i < n; i += 2, ++j) {
            ans[i] = barcodes[j];
        }
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1000-1099/1054.Distant%20Barcodes/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
