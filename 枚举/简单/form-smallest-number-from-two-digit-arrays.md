# 2605. 从两个数字数组里生成最小数字

枚举 · 简单　|　[力扣原题](https://leetcode.cn/problems/form-smallest-number-from-two-digit-arrays/)　|　[返回本类目录](../README.md)

## 题目

给你两个只包含 1 到 9 之间数字的数组&nbsp;<code>nums1</code> 和&nbsp;<code>nums2</code>&nbsp;，每个数组中的元素 <strong>互不相同</strong>&nbsp;，请你返回 <strong>最小</strong> 的数字，两个数组都 <strong>至少</strong> 包含这个数字的某个数位。
<p>&nbsp;</p>

<p><strong>示例 1：</strong></p>

<pre><b>输入：</b>nums1 = [4,1,3], nums2 = [5,7]
<b>输出：</b>15
<b>解释：</b>数字 15 的数位 1 在 nums1 中出现，数位 5 在 nums2 中出现。15 是我们能得到的最小数字。
</pre>

<p><strong>示例 2：</strong></p>

<pre><b>输入：</b>nums1 = [3,5,2,6], nums2 = [3,1,7]
<b>输出：</b>3
<b>解释：</b>数字 3 的数位 3 在两个数组中都出现了。
</pre>

<p>&nbsp;</p>

<p><strong>提示：</strong></p>

<ul>
    <li><code>1 &lt;= nums1.length, nums2.length &lt;= 9</code></li>
    <li><code>1 &lt;= nums1[i], nums2[i] &lt;= 9</code></li>
    <li>每个数组中，元素 <strong>互不相同</strong>&nbsp;。</li>
</ul>

## 解题思路

**哈希表或数组 + 枚举**

方法一对每个数对都比较一次。公共数字一旦存在，最小公共值就是答案，不必再看拼接；若不存在，只需两侧最小值拼接。

用集合求交后取 $\min$，或直接取 $\min(\textit{nums1})$ 与 $\min(\textit{nums2})$ 拼接，将双重循环降为线性扫描。

## 解题过程

我们可以用哈希表或数组记录数组 $\textit{nums1}$ 和 $\textit{nums2}$ 中的数字，然后枚举 $1 \sim 9$，如果 $i$ 在两个数组中都出现了，那么 $i$ 就是最小的数字。否则我们取 $\textit{nums1}$ 中的数字 $a$ 和 $\textit{nums2}$ 中的数字 $b$，将 $a$ 和 $b$ 拼接成两个数字，取其中较小的数字即可。

时间复杂度 $O(m + n)$，空间复杂度 $O(C)$。其中 $m$ 和 $n$ 分别是数组 $\textit{nums1}$ 和 $\textit{nums2}$ 的长度；而 $C$ 是数组 $\textit{nums1}$ 和 $\textit{nums2}$ 中数字的范围，本题中 $C = 10$。

## TypeScript 答案

```ts
function minNumber(nums1: number[], nums2: number[]): number {
    const s1: boolean[] = new Array(10).fill(false);
    const s2: boolean[] = new Array(10).fill(false);
    for (const x of nums1) {
        s1[x] = true;
    }
    for (const x of nums2) {
        s2[x] = true;
    }
    let a = 0;
    let b = 0;
    for (let i = 1; i < 10; ++i) {
        if (s1[i] && s2[i]) {
            return i;
        }
        if (a === 0 && s1[i]) {
            a = i;
        }
        if (b === 0 && s2[i]) {
            b = i;
        }
    }
    return Math.min(a * 10 + b, b * 10 + a);
}
```

题面与解法来源：[LeetCode Wiki · Doocs](https://github.com/doocs/leetcode/blob/2dd7e69d8815f946f1396285892a643343b461fe/solution/2600-2699/2605.Form%20Smallest%20Number%20From%20Two%20Digit%20Arrays/README.md)。许可及改编说明见[来源说明](../../来源说明.md)。
