# 3821. 二进制中恰好K个1的第N小整数

组合数学 · 困难　|　[力扣原题](https://leetcode.cn/problems/find-nth-smallest-integer-with-k-one-bits/)　|　[返回本类目录](../README.md)

## 题目

<p>给你两个正整数 <code>n</code> 和 <code>k</code>。</p>

<p>返回一个整数，表示其二进制表示中&nbsp;<strong>恰好&nbsp;</strong>包含 <code>k</code> 个 1 的第 <code>n</code> 小的正整数。题目保证答案&nbsp;<strong>严格小于</strong> <code>2<sup>50</sup></code>。</p>

<p>&nbsp;</p>

<p><strong class="example">示例 1：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 4, k = 2</span></p>

<p><strong>输出：</strong> <span class="example-io">9</span></p>

<p><strong>解释：</strong></p>

<p>二进制表示中恰好包含 <code>k = 2</code> 个 1 的前 4 个正整数分别是：</p>

<ul>
    <li><code>3 = 11<sub>2</sub></code></li>
    <li><code>5 = 101<sub>2</sub></code></li>
    <li><code>6 = 110<sub>2</sub></code></li>
    <li><code>9 = 1001<sub>2</sub></code></li>
</ul>
</div>

<p><strong class="example">示例 2：</strong></p>

<div class="example-block">
<p><strong>输入：</strong> <span class="example-io">n = 3, k = 1</span></p>

<p><strong>输出：</strong> <span class="example-io">4</span></p>

<p><strong>解释：</strong></p>

<p>二进制表示中恰好包含 <code>k = 1</code> 个 1 的前 3 个正整数分别是：</p>

<ul>
    <li><code>1 = 1<sub>2</sub></code></li>
    <li><code>2 = 10<sub>2</sub></code></li>
    <li><code>4 = 100<sub>2</sub></code></li>
</ul>
</div>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= n &lt;= 2<sup>50</sup></code></li>
    <li><code>1 &lt;= k &lt;= 50</code></li>
    <li>答案严格小于 <code>2<sup>50</sup></code>。</li>
</ul>

## 解题思路

**组合数学 + 贪心**

求二进制恰好 $k$ 个 $1$ 的第 $n$ 小正整数，答案小于 $2^{50}$。枚举自然数并计数位会远超时限。

从高位到低位决定该位是否放 $1$：若低 $i$ 位放满剩余 $k$ 个 $1$ 的组合数小于 $n$，则当前位必须为 $1$。

预处理 $\binom{i}{k}$，自第 $49$ 位向下：若 $n>C(i,k)$ 则置位、扣除组合数并减少剩余 $1$ 的个数。

试填保证字典序意义下第 $n$ 个恰好 $k$ 个 $1$ 的数被唯一确定。

## 解题过程

我们需要找到第 $n$ 个二进制表示中恰好包含 $k$ 个 $1$ 的正整数。我们可以从高位到低位依次确定每一位是 $0$ 还是 $1$。

假设当前处理的是第 $i$ 位（从 $49$ 开始到 $0$），如果我们将该位设置为 $0$，那么剩下的 $k$ 个 $1$ 需要从低 $i$ 位中选择，可能的组合数为 $C(i, k)$。如果 $n$ 大于 $C(i, k)$，说明第 $n$ 个数的第 $i$ 位必须是 $1$，我们将该位设置为 $1$，并将 $n$ 减去 $C(i, k)$，同时将 $k$ 减 $1$（因为我们已经使用了一个 $1$）。否则，我们将该位设置为 $0$。

我们重复上述过程，直到处理完所有位或者 $k$ 减为 $0$。

时间复杂度 $O(\log^2 M)$，空间复杂度 $O(\log^2 M)$。其中 $M$ 是答案的上限 $2^{50}$。

## TypeScript 答案

```ts
const MX = 50;
const c: bigint[][] = Array.from({ length: MX }, () => Array(MX + 1).fill(0n));

for (let i = 0; i < MX; i++) {
    c[i][0] = 1n;
    for (let j = 1; j <= i; j++) {
        c[i][j] = c[i - 1][j - 1] + c[i - 1][j];
    }
}

function nthSmallest(n: number, k: number): number {
    let nn = BigInt(n);
    let ans = 0n;
    for (let i = 49; i >= 0; i--) {
        if (nn > c[i][k]) {
            nn -= c[i][k];
            ans |= 1n << BigInt(i);
            if (--k === 0) {
                break;
            }
        }
    }
    return Number(ans);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/3800-3899/3821.Find%20Nth%20Smallest%20Integer%20With%20K%20One%20Bits/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
