# 1879. 两个数组最小的异或值之和

动态规划 · 困难　|　[力扣原题](https://leetcode.cn/problems/minimum-xor-sum-of-two-arrays/)　|　[返回本类目录](../README.md)

## 题目

<p>给你两个整数数组 <code>nums1</code> 和 <code>nums2</code> ，它们长度都为 <code>n</code> 。</p>

<p>两个数组的 <strong>异或值之和</strong> 为 <code>(nums1[0] XOR nums2[0]) + (nums1[1] XOR nums2[1]) + ... + (nums1[n - 1] XOR nums2[n - 1])</code> （<strong>下标从 0 开始</strong>）。</p>

<ul>
    <li>比方说，<code>[1,2,3]</code> 和 <code>[3,2,1]</code> 的 <strong>异或值之和</strong> 等于 <code>(1 XOR 3) + (2 XOR 2) + (3 XOR 1) = 2 + 0 + 2 = 4</code> 。</li>
</ul>

<p>请你将 <code>nums2</code> 中的元素重新排列，使得 <strong>异或值之和</strong> <strong>最小</strong> 。</p>

<p>请你返回重新排列之后的 <strong>异或值之和</strong> 。</p>

<p> </p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>nums1 = [1,2], nums2 = [2,3]
<b>输出：</b>2
<b>解释：</b>将 <code>nums2</code> 重新排列得到 <code>[3,2] 。</code>
异或值之和为 (1 XOR 3) + (2 XOR 2) = 2 + 0 = 2 。</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>nums1 = [1,0,3], nums2 = [5,3,4]
<b>输出：</b>8
<b>解释：</b>将 <code>nums2 重新排列得到</code> <code>[5,4,3] 。</code>
异或值之和为 (1 XOR 5) + (0 XOR 4) + (3 XOR 3) = 4 + 4 + 0 = 8 。
</pre>

<p> </p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>n == nums1.length</code></li>
    <li><code>n == nums2.length</code></li>
    <li><code>1 &lt;= n &lt;= 14</code></li>
    <li><code>0 &lt;= nums1[i], nums2[i] &lt;= 10<sup>7</sup></code></li>
</ul>

## 解题思路

**状态压缩动态规划**

将 $\textit{nums2}$ 重排后与 $\textit{nums1}$ 对应异或再求和，求最小值。 $n\le 14$，排列有 $n!$ 种，穷举偏紧，适合状压。

$f[i][j]$ 表示已配 $\textit{nums1}$ 的前 $i$ 个、所用 $\textit{nums2}$ 下标集合为 $j$ 的最小异或和。枚举 $j$ 中最后一个匹配的 $k$，由 $f[i-1][j\oplus 2^k]$ 转移。

## 解题过程

我们注意到 $n \leq 14$，因此，我们可以考虑使用状态压缩动态规划的方法求解本题。

我们用一个长度为 $n$ 的二进制数表示当前的状态，第 $i$ 位为 $1$ 表示 $\textit{nums2}[i]$ 已经被选择，为 $0$ 表示 $\textit{nums2}[i]$ 还未被选择。

我们定义 $f[i][j]$ 表示 $\textit{nums1}$ 的前 $i$ 个数中，选择了 $\textit{nums2}$ 的 $i$ 个数，且当前所选数字的状态为 $j$ 时，数组 $\textit{nums1}$ 和 $\textit{nums2}$ 的异或值之和的最小值。初始时 $f[0][0]=0$，其余 $f[i][j]=+\infty$。

我们可以枚举 $\textit{nums1}$ 的第 $i$ 个数 $x$，然后在 $[0,2^n)$ 的范围内枚举状态 $j$，转移方程为 $f[i][j]=\min(f[i][j],f[i-1][j\oplus 2^k]+(x\oplus \textit{nums2}[k]))$，其中 $k$ 是 $j$ 的二进制表示中的某个 $1$ 所在的位置。

最后答案为 $f[n][2^n-1]$。

时间复杂度 $O(n^2 2^n)$，空间复杂度 $O(n 2^n)$。其中 $n$ 是数组的长度。

## TypeScript 答案

```ts
function minimumXORSum(nums1: number[], nums2: number[]): number {
    const n = nums1.length;
    const f: number[][] = Array(n + 1)
        .fill(0)
        .map(() => Array(1 << n).fill(1 << 30));
    f[0][0] = 0;
    for (let i = 1; i <= n; ++i) {
        for (let j = 0; j < 1 << n; ++j) {
            for (let k = 0; k < n; ++k) {
                if (((j >> k) & 1) === 1) {
                    f[i][j] = Math.min(f[i][j], f[i - 1][j ^ (1 << k)] + (nums1[i - 1] ^ nums2[k]));
                }
            }
        }
    }
    return f[n][(1 << n) - 1];
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/1800-1899/1879.Minimum%20XOR%20Sum%20of%20Two%20Arrays/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
