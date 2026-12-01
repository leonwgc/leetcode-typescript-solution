# 3934. 最短唯一子数组

后缀数组 · 困难　|　[力扣原题](https://leetcode.cn/problems/smallest-unique-subarray/)　|　[返回本类目录](../README.md)

## 题目

<p>给你一个整数数组 <code>nums</code> 。</p>

<p>找出 <code>nums</code> 中与其他任何 <strong>子数组</strong> 均 <strong>不</strong> <strong>相同</strong> 的 <strong>子数组</strong> 的 <strong>最小 </strong>长度。</p>

<p>返回一个整数，表示此类 <strong>子数组</strong> 的 <strong>最小可能长度</strong> 。</p>

<p><strong>子数组</strong> 是数组中的一个连续的非空元素序列。</p>

<p>如果两个 <strong>子数组</strong> 具有相同的长度，并且对应位置的元素也相同，则认为这两个 <strong>子数组</strong> 是相同的。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [3,3,3]</span></p>

<p><strong>输出：</strong> <span class="example-io">3</span></p>

<p><strong>解释：</strong></p>

<ul>
    <li>长度为 1 的子数组：<code>[3]</code> → 出现 3 次</li>
    <li>长度为 2 的子数组：<code>[3, 3]</code> → 出现 2 次</li>
    <li>长度为 3 的子数组：<code>[3, 3, 3]</code> → 出现 1 次</li>
</ul>

<p>子数组 <code>[3, 3, 3]</code> 是唯一的，因此最小唯一子数组的长度为 3。</p>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [2,1,2,3,3]</span></p>

<p><strong>输出：</strong> <span class="example-io">1</span></p>

<p><strong>解释：</strong></p>

<p>长度为 1 的子数组：</p>

<ul>
    <li><code>[2]</code> → 出现 2 次</li>
    <li><code>[1]</code> → 出现 1 次</li>
    <li><code>[3]</code> → 出现 2 次</li>
</ul>
子数组 <code>[1]</code> 是唯一的，因此最小唯一子数组的长度为 1。</div>

<p><strong class="example">示例 3：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">nums = [1,1,2,2,1]</span></p>

<p><strong>输出：</strong> <span class="example-io">2</span></p>

<p><strong>解释：</strong></p>

<p>长度为 1 的子数组：</p>

<ul>
    <li><code>[1]</code> → 出现 3 次</li>
    <li><code>[2]</code> → 出现 2 次</li>
</ul>

<p>长度为 2 的子数组：</p>

<ul>
    <li><code>[1, 1]</code> → 出现 1 次</li>
    <li><code>[1, 2]</code> → 出现 1 次</li>
    <li><code>[2, 2]</code> → 出现 1 次</li>
    <li><code>[2, 1]</code> → 出现 1 次</li>
</ul>
至少有一个长度为 2 的子数组是唯一的，因此最小唯一子数组的长度为 2。</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums.length &lt;= 10<sup>5</sup></code></li>
    <li><code>1 &lt;= nums[i] &lt;= 10<sup>5</sup></code></li>
</ul>

## 解题思路

**二分查找 + 倍增**

$n$ 达到 $10^5$，滚动哈希会碰撞。唯一长度仍然单调，二分的对象还是长度，判定时需要精确比较窗口。

长度为 $2^k$ 的窗口可以由两段长度为 $2^{k-1}$ 的窗口拼出来。任意长度 $L$ 的窗口，也能被它开头和结尾各一段长度为 $2^k$ 的窗口盖住，其中 $k=\lfloor\log_2 L\rfloor$。

两段编号都相同，整个窗口就相同。先按这个规则从短到长给窗口编号，二分时只统计这一对数出现了几次。

## 解题过程

我们把从下标 $i$ 开始、长度为 $2^k$ 的子数组编成 $\textit{names}[k][i]$。第 $0$ 层就是 $\textit{nums}$ 本身。由第 $k$ 层生成下一层时，把 $\textit{names}[k][i]$ 和 $\textit{names}[k][i+2^k]$ 配成一对，相同的配对同一个编号。 $2\cdot\textit{half}>n$ 时停止，更长的块已经放不进数组。

最短唯一长度对长度单调，在 $[1, n]$ 上二分。对于长度 $L$，令 $k=\lfloor\log_2 L\rfloor$。起点为 $i$ 的窗口由 $\textit{names}[k][i]$ 和 $\textit{names}[k][i+L-2^k]$ 确定：这两段分别是窗口的前 $2^k$ 个元素和后 $2^k$ 个元素，合起来盖住整个窗口。统计每个数对出现的次数，有数对只出现一次就说明该长度可行，二分向左收缩，否则向右。

时间复杂度 $O(n\log^2 n)$，空间复杂度 $O(n\log n)$。

## TypeScript 答案

```ts
function smallestUniqueSubarray(nums: number[]): number {
    const n = nums.length;
    const key = (a: number, b: number): number => a * 2 ** 17 + b; // a pair of names as one exact number: every name is below 2^17
    const names: number[][] = [nums]; // names[k][i] is equal for equal windows of length 2^k starting at i
    for (let half = 1; 2 * half <= n; half *= 2) {
        // blocks of 2, 4, 8, ... while they fit
        const ids = new Map<number, number>(); // pair of halves -> number of the whole window
        const block = names.at(-1)!,
            whole: number[] = [];
        for (let i = half; i < block.length; i++) {
            const pair = key(block[i - half], block[i]);
            if (!ids.has(pair)) ids.set(pair, ids.size);
            whole.push(ids.get(pair)!);
        }
        names.push(whole);
    }

    const found = (length: number): boolean => {
        // is some window of this length unique?
        const k = 31 - Math.clz32(length); // its first 2^k elements and its last 2^k cover it
        const block = names[k],
            shift = length - 2 ** k,
            count = new Map<number, number>();
        for (let i = shift; i < block.length; i++) {
            const pair = key(block[i - shift], block[i]);
            count.set(pair, (count.get(pair) ?? 0) + 1);
        }
        return [...count.values()].includes(1);
    };

    let lo = 1,
        hi = n; // the first length that works is in lo..hi
    while (lo < hi) {
        const mid = (lo + hi) >> 1;
        if (found(mid)) hi = mid;
        else lo = mid + 1;
    }
    return lo;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3900-3999/3934.Smallest%20Unique%20Subarray/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
