# 2425. 所有数对的异或和

脑筋急转弯 · 中等　|　[力扣原题](https://leetcode.cn/problems/bitwise-xor-of-all-pairings/)　|　[返回本类目录](../README.md)

## 题目

<p>给你两个下标从 <strong>0</strong>&nbsp;开始的数组&nbsp;<code>nums1</code> 和&nbsp;<code>nums2</code>&nbsp;，两个数组都只包含非负整数。请你求出另外一个数组&nbsp;<code>nums3</code>&nbsp;，包含 <code>nums1</code>&nbsp;和 <code>nums2</code>&nbsp;中 <strong>所有数对</strong>&nbsp;的异或和（<code>nums1</code>&nbsp;中每个整数都跟 <code>nums2</code>&nbsp;中每个整数 <strong>恰好</strong>&nbsp;匹配一次）。</p>

<p>请你返回 <code>nums3</code>&nbsp;中所有整数的 <strong>异或和</strong>&nbsp;。</p>

<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>nums1 = [2,1,3], nums2 = [10,2,5,0]
<b>输出：</b>13
<strong>解释：</strong>
一个可能的 nums3 数组是 [8,0,7,2,11,3,4,1,9,1,6,3] 。
所有这些数字的异或和是 13 ，所以我们返回 13 。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>nums1 = [1,2], nums2 = [3,4]
<b>输出：</b>0
<strong>解释：</strong>
所有数对异或和的结果分别为 nums1[0] ^ nums2[0] ，nums1[0] ^ nums2[1] ，nums1[1] ^ nums2[0] 和 nums1[1] ^ nums2[1] 。
所以，一个可能的 nums3 数组是 [2,5,1,6] 。
2 ^ 5 ^ 1 ^ 6 = 0 ，所以我们返回 0 。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums1.length, nums2.length &lt;= 10<sup>5</sup></code></li>
    <li><code>0 &lt;= nums1[i], nums2[j] &lt;= 10<sup>9</sup></code></li>
</ul>

## 解题思路

**脑筋急转弯 + 位运算**

笛卡尔积有 $mn$ 个异或， $m,n \le 10^5$ 不能枚举。同一数异或偶数次抵消、奇数次保留，故 $\textit{nums1}[i]$ 对答案的贡献取决于 $n$ 的奇偶。

若 $n$ 为奇数，则 $\textit{nums1}$ 的全体异或进入答案；若 $m$ 为奇数，则 $\textit{nums2}$ 的全体异或进入答案。二者再异或即为配对异或的总结果。

## 解题过程

由于数组的每个元素都会与另一个数组的每个元素进行异或，我们知道，同一个数异或两次，结果不变，即 $a \oplus a = 0$。因此，我们只需要统计数组的长度，就能知道每个元素与另一个数组的每个元素进行异或的次数。

如果 $\textit{nums2}$ 数组长度为奇数，那么相当于 $\textit{nums1}$ 中每个元素都与 $\textit{nums2}$ 中的每个元素进行了奇数次异或，因此 $\textit{nums1}$ 数组的最终异或结果即为 $\textit{nums1}$ 数组的所有元素异或的结果。如果为偶数，那么相当于 $\textit{nums1}$ 中每个元素都与 $\textit{nums2}$ 中的每个元素进行了偶数次异或，因此 $\textit{nums1}$ 数组的最终异或结果为 0。

同理，我们可以得知 $\textit{nums2}$ 数组的最终异或结果。

最终把两个异或结果再异或一次，即可得到最终结果。

时间复杂度 $O(m+n)$。其中 $m$ 和 $n$ 分别为数组 $\textit{nums1}$ 和 $\textit{nums2}$ 的长度。

## TypeScript 答案

```ts
function xorAllNums(nums1: number[], nums2: number[]): number {
    let ans = 0;
    if (nums2.length % 2 != 0) {
        ans ^= nums1.reduce((a, c) => a ^ c, 0);
    }
    if (nums1.length % 2 != 0) {
        ans ^= nums2.reduce((a, c) => a ^ c, 0);
    }
    return ans;
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2400-2499/2425.Bitwise%20XOR%20of%20All%20Pairings/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
